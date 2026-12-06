---
title: "CSS 애니메이션"
date: 2025-03-17 15:14:00 +0900
categories: [프로그래머스 데브코스, CSS]
tags: [study, programmers, css, animation]
image:
  path: https://github.com/user-attachments/assets/718ddf80-2cce-4a4a-ac9a-4a74b3df1f44
  alt: "CSS 애니메이션 글 표지"
---

## CSS 애니메이션

### <span class="orangepen">**transfrom**</span>

- 요소를 이동, 회전, 크기 조절 등을 할 때 사용  
    
    | 속성값              | 설명                                                     |
    | ------------------- | -------------------------------------------------------- |
    | **scale**(x, y)     | 요소 크기를 몇 배율로 조정  (예: scale(1.2, 1.2))        |
    | **skew**(x, y)      | 요소를 x, y축 방향으로 비틀기                            |
    | **translate**(x, y) | 요소를 x, y축 방향으로 이동 (예: translate(50px, 100px)) |
    | **rotate**(각도)    | 요소를 지정된 각도만큼 회전 (예: rotate(45deg))          |

---

### <span class="orangepen">**transition**</span>

- CSS 속성 변경 시, **애니메이션 효과 부여**
    
    ```css
    div {
    	transition: 속성명 지속시간 속도조절함수 시작대기시간;
    }
    ```
    
    - **속성명**: 어떤 속성에 애니메이션을 적용할지 지정   
    (`all`, `background-color`, `width` 등)  
    - **지속시간**: 애니메이션이 얼마나 오래 지속될지 설정 (ex: `0.5s`)  
    - **속도조절함수**: 애니메이션 속도를 어떻게 조절할지 설정   
    (`ease`, `linear`, `ease-in`, `ease-out`, `ease-in-out`, `cubic-bezier` 등)  
    - **시작대기시간**: 애니메이션이 시작되기까지의 대기 시간 설정 (ex: `1s`)  

---

### <span class="orangepen">**animation**</span>

- CSS로 **해당 요소 자체**에 **애니메이션 효과 부여**
    
    ```css
    div {
    	animation: 애니메이션명 지속시간 속도조절함수 반복횟수 방향 시작대기시간;
    }
    ```
    
    - **애니메이션명** : 애니메이션 이름 지정  
    - **지속시간**: 사이클마다 애니메이션이 얼마나 지속될지 설정 (ex: `0.5s`)  
    - **속도조절함수**: 애니메이션 속도를 어떻게 조절할지 설정   
    (`ease`, `linear`, `ease-in`, `ease-out`, `ease-in-out`, `cubic-bezier` 등)  
    - **반복횟수**: 애니메이션을 얼마나 반복할지 설정   
    (`infinite:무한반복` 등)  
    - **방향**: 애니메이션 방향을 어떻게 할지 설정   
    (`normal`, `reverse`, `nalternate(왕복)` 등)  
    - **시작대기시간**: 애니메이션이 시작되기까지의 대기 시간 설정 (ex: `1s`)  

---

### <span class="pinkpen">**@keyframes**</span>

- CSS **애니메이션 동작을 정의**하는 규칙
    
    ```css
    @keyframes 애니메이션명 {
    	0% {
    		스타일속성1;
    	}
    	100% {
    		스타일속성2;
    	}
    }
    ```
    
    - **애니메이션명** : **`animation`** 속성에서 사용할 이름  
    - **0%**: 애니메이션이 시작 시 적용할 스타일  
    - **100%**: 애니메이션이 끝날 때 적용할 스타일  
    - 원하는 만큼 중간 지점을 추가할 수 있음  