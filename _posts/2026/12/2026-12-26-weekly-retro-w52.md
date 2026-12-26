---
title: "1.5가 15가 되고, 한 번 누른 버튼이 두 건을 만들 때"
date: 2026-12-26 17:00:00 +0900
categories: [회고, 2026-12]
tags: [retrospective, weekly, react, tanstack-query, idempotency]
description: "입력 · 저장 · 조회에서 화면이 너무 일찍 확신한 순간들"
# 태그는 검색에 도움이 되는 구체적인 주제를 사용합니다. 영어 태그는 소문자로 적습니다.
image:
  path: /assets/img/weekly-retro.png
  alt: "GunBlog 주간 회고"
# 직접 만든 표지가 있다면 image의 경로와 대체 텍스트를 바꿉니다.
---

## **💭 궁금해진 계기**

금액 칸에 `1.5`를 쳤는데 `15`가 저장됐다는 제보를 받았다. 정수만 받는 칸이라 소수점은 무시되는 게 맞다.    
그런데 「무시한다」는 게 정확히 무엇이었을까?

같은 무렵 두 가지 일이 더 있었다. 저장 버튼을 빠르게 두 번 누르면 신청이 두 건 생겼고,    
아직 불러오는 중인 데이터를 「없음」으로 판단해 버리는 화면이 있었다.    
셋을 나란히 놓으니 한 가지 질문이 남았다. **화면은 언제 「확실하다」고 말해도 될까?**  

> 예시 코드는 실제 코드의 구조만 남기고 이름과 도메인을 바꿨다.  

---

## **1. 1.5는 왜 15가 됐을까?**

정수 금액 칸은 입력이 바뀔 때마다 숫자만 남기고 천 단위 콤마를 붙였다.  

```ts
// before
const handleChange = (e) => {
  const raw = e.target.value; // '1.5'
  onChange(toAmount(digitsOnly(raw))); // digitsOnly → '15'
};
```  

`digitsOnly`는 숫자가 아닌 글자를 **지운다.** 지우면 양옆의 숫자가 붙는다.    
사용자는 「1과 0.5」를 뜻했는데, 화면은 「1과 5」만 보고 둘을 이어 붙였다.    
입력을 걸러 내는 일은 안전해 보이지만, 걸러 낸 결과가 원래 뜻과 다른 값이 될 수 있다.  

| 입력 방식 | before | 사용자가 뜻한 것 | after |
| --- | --- | --- | --- |
| `1` `.` `5`를 차례로 침 | 15 | 1.5 (정수 칸이라 1) | **1** · 「정수만 입력할 수 있습니다」 안내 |
| `1,500.75`를 붙여 넣음 | 150075 | 1500.75 (정수 칸이라 1500) | **1500** · 안내 |
| `12a3e45`를 침 | 12345 | 12345 | 12345 (그대로) |

고친 방법은 두 가지다. 한 글자씩 칠 때는 점과 **점 바로 뒤에 이어 친 숫자**를 받지 않는다.    
붙여 넣을 때는 점 뒤를 통째로 버린다.  

```ts
// after — 한 글자 입력이면 그 글자가 무엇인지 보고 판단
const rejectedAt = rejectFractionKey(shown, raw, caret, lastRejectedAt);
if (rejectedAt !== null) {
  e.target.value = shown; // 값은 그대로, 커서만 제자리
  onRejectFraction?.(); // 「정수만 입력할 수 있습니다」
  return;
}
const intPart = beforeDot(raw); // 붙여 넣기 '1,500.75' → '1,500'
onChange(toAmount(digitsOnly(intPart)));
```  

고치다 보니 더 놀라운 것을 찾았다. 기존 테스트 하나가 바로 이 버그를 **정답으로 검사하고 있었다.**  

```diff
- await user.type(input, '12a3e4.5');
- expect(input).toHaveValue('12,345');   // 4.5 가 45 로 붙는 게 「정답」이었다
+ await user.type(input, '12a3e45');
+ expect(input).toHaveValue('12,345');
```  

테스트를 쓸 때는 「문자가 섞여도 숫자만 남는다」를 보려고 했을 것이다.    
그런데 입력에 점이 섞여 있었고, 그 결과까지 기대값에 들어가 버렸다.    
테스트가 통과한다는 것은 코드가 **기대값과 같다**는 뜻일 뿐이다. 기대값이 맞는지는 따로 확인해야 한다.  

**정리**

- 입력 필터는 「지우기」보다 「받지 않기」가 안전하다. 지우면 남은 글자가 붙어서 다른 값이 된다.  
- 받지 않을 때는 이유를 알려 준다. 아무 말 없이 무시하면 사용자는 키가 안 눌린 줄 안다.  
- 테스트의 입력에 의도하지 않은 경우가 섞여 있지 않은지 본다.    
  섞여 있으면 그 경우의 기대값도 정말 맞는지 따진다.  

---

## **2. 한 번 눌렀는데 왜 두 건이 생겼을까?**  

신청 창의 저장 버튼에는 이미 두 겹의 방어가 있다고 생각했다.  

1. 저장 중(`isPending`)이면 버튼을 비활성화한다.  
2. 요청마다 `requestId`를 보내고, 서버는 같은 ID를 두 번 받으면 한 건만 만든다(멱등 키).  

그런데도 빠르게 두 번 누르면 두 건이 생겼다. 두 방어 모두 구멍이 있었다.  

**첫 번째 구멍: `isPending`은 다음 렌더에야 바뀐다.**    
`mutate`를 부르면 상태가 바뀌고, 그 상태가 화면에 반영되는 것은 다음 렌더다.    
그 사이에 들어온 두 번째 클릭은 아직 활성 상태인 버튼을 누른다.  

**두 번째 구멍: ID를 누를 때마다 새로 만들었다.**  

```ts
// before
mutationFn: (body) => api.create({ ...body, requestId: crypto.randomUUID() }),
```  

클릭이 두 번이면 ID도 두 개다. 서버 입장에서는 서로 다른 요청 두 건이니, 중복 방지가 걸릴 이유가 없다.    
멱등 키는 「같은 의도」에 같은 값을 줘야 의미가 있다.  

```ts
// after — 창이 열려 있는 동안, 내용이 같으면 같은 ID
export function useRequestId() {
  const last = useRef<{ key: string; id: string } | null>(null);
  return useCallback((content: unknown) => {
    const key = JSON.stringify(content);
    if (last.current?.key !== key) last.current = { key, id: crypto.randomUUID() };
    return last.current.id;
  }, []);
}

// 저장 버튼 — 렌더를 기다리지 않는 잠금
const submitting = useRef(false);
async function submit() {
  if (submitting.current) return;
  submitting.current = true;
  try {
    await create.mutateAsync({ ...body, requestId: requestIdFor(body) });
  } finally {
    submitting.current = false;
  }
}
```  

| 방어 | 막는 것 | 못 막는 것 |
| --- | --- | --- |
| `isPending`으로 버튼 비활성화 | 저장이 진행 중일 때 누르는 클릭 | 같은 렌더 안에 들어온 두 번째 클릭 |
| `useRef` 잠금 | 같은 창에서 빠르게 누른 두 번째 클릭 | 다른 탭 · 네트워크 재전송 |
| 내용 기반 `requestId` | 같은 내용으로 다시 보낸 요청 (서버가 판단) | 내용을 바꿔서 다시 보낸 것 (의도한 새 요청으로 본다) |

**정리**  

- 중복 저장은 화면에서 막는 것과 서버가 막는 것이 따로 있다. 화면의 잠금은 렌더를 기다리지 않는 `ref`로 한다.  
- 멱등 키는 「클릭마다」가 아니라 「같은 의도마다」 같은 값이어야 한다.    
  키를 언제 새로 만드는지가 설계의 전부다.  

---

## **3. 「없음」과 「아직 모름」은 어떻게 구분할까?**  

두 화면에서 같은 실수가 있었다.  

- **연결된 거래처 표시:** 자재에 연결된 거래처를 거래처 목록에서 찾아 이름을 보여 준다.    
  목록에서 찾지 못하면 ID 앞 8자리를 보여 줬다. 그런데 「찾지 못함」에는 두 가지 경우가 섞여 있었다.    
  목록을 아직 못 받은 경우와, 목록을 다 받았는데 정말 없는 경우(연결이 끊긴 데이터)다.  
- **빈 목록 이동:** 볼 프로젝트가 하나도 없는 사용자는 빈 대시보드 대신 목록 화면으로 보내고 싶었다.    
  「목록이 비었으면 이동」이라고만 쓰면, 아직 조회를 시작하지도 않았을 때도 이동해 버린다.  

조회 상태를 표로 놓으면 차이가 보인다. (TanStack Query v5 기준)  

| 상황 | `isPending` | `isLoading` | `isSuccess` | `data` | 「없음」이라고 해도 되나? |
| --- | --- | --- | --- | --- | --- |
| 조회가 꺼져 있음 (토큰 대기) | true | **false** | false | 없음 | 아니다 |
| 불러오는 중 | true | true | false | 없음 | 아니다 |
| 실패 | false | false | false | 없음 | 아니다 (오류를 보여 준다) |
| 성공 · 비어 있음 | false | false | true | `[]` | **그렇다** |

함정은 첫 줄이었다. 조회가 꺼져 있으면 `isLoading`은 `false`다.    
v5에서 `isLoading`은 `isPending && isFetching`이라서, 가져오는 중이 아니면 거짓이 된다.    
「로딩이 아니고 목록이 비었다」로 판단하면, 조회를 시작하기도 전에 「없음」이 된다.  

```ts
// 빈 목록 이동 — 「확실히 비었다」일 때만
if (!isPending && !isError && projects.length === 0) {
  router.replace('/projects');
}

// 연결 끊긴 거래처 — 목록을 다 받은 뒤에만 「없음」
const isMissing = (id: string) => query.isSuccess && !byId.has(id);
const name = (id: string) => byId.get(id)?.name ?? (isMissing(id) ? '연결 끊긴 거래처' : `${id.slice(0, 8)}…`);
```

「없음」이라는 판단은 결과가 크다. 거래처의 경우 「연결 끊김」으로 보이면 오류 색으로 표시하고 저장을 막는다.    
화면을 옮기는 일도 되돌리기 어렵다. 그래서 확실할 때만 그렇게 판단해야 한다.  

**정리**

- 「데이터 없음」은 **조회가 성공했고 결과가 비었을 때만** 말한다. 로딩 · 꺼짐 · 실패는 모두 「아직 모름」이다.  
- `isLoading`으로 「끝났다」를 판단하지 않는다. 꺼진 조회에서는 거짓이다.   
`isSuccess`나 `!isPending`을 쓴다.  
- 판단이 이동 · 저장 차단처럼 큰 동작으로 이어질수록 조건을 좁게 잡는다.  

---

## **🌱 돌아보며**

- 세 일 모두 화면이 **너무 일찍 확신했다.** 점을 지우고, 버튼이 이미 잠겼다고, 목록이 비었다고 확신했다.      
  확신하기 전에 「정말 그런가, 아직 모르는가」를 한 번 더 묻는 것이 이번 수정의 공통점이었다.  
- 테스트도 확신의 한 형태다. 통과하는 테스트가 버그를 지키고 있을 수 있다.  

---  
  