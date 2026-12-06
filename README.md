# GunBlog

개발하며 배우고 정리한 내용을 기록하는 이재건의 IT 블로그입니다.  

웹 개발 기초, JavaScript, TypeScript, React, 알고리즘, 기술 면접 준비 등
공부한 내용을 글로 남깁니다.  

**블로그:** [https://79gun79.github.io](https://79gun79.github.io)  

## 사용 기술

- [Jekyll](https://jekyllrb.com/)로 정적 사이트를 생성하고 [Chirpy 테마](https://github.com/cotes2020/jekyll-theme-chirpy)를 사용합니다.  
- 테마의 JavaScript 자산은 Rollup과 Babel로 빌드합니다.  
- GitHub Actions에서 사이트를 빌드해 GitHub Pages에 배포합니다.  

## 로컬에서 실행하기

Ruby와 Bundler가 설치된 환경에서 실행합니다.  
GitHub Actions에서는 Ruby 3.3을 사용합니다.  

```bash
bundle install
bundle exec jekyll serve
```

블로그는 `http://localhost:4000`에서 확인할 수 있습니다.  

테마의 JavaScript를 수정했다면 Node.js 환경에서 다시 빌드합니다.  

```bash
npm install
npm run build:js
```

## 글 작성하기

새 글을 쓸 때는 [글 템플릿](docs/post-template.md)을 복사해 제목, 날짜, 카테고리, 태그를 채웁니다.

글은 `_posts/연도/월/` 폴더에 날짜가 포함된 파일 이름으로 작성합니다.
예: `_posts/2025/03/2025-03-04-HTML1.md`
파일 이름의 날짜가 작성일로 사용됩니다. 글을 완성하면 `published: false`를 `true`로 바꾸고 제목, 카테고리, 태그를 채웁니다.

```yaml
---
title: "글 제목"
published: false
categories: [카테고리]
tags: [태그]
---
```

사이트 이름, 주소, 언어 등은 `_config.yml`에서 설정합니다.

## 배포

- `main` 브랜치에 블로그 소스를 푸시하면  
  [GitHub Actions 배포 워크플로](.github/workflows/pages-deploy.yml)가 실행됩니다.
- 워크플로가 Jekyll 사이트를 빌드하고 GitHub Pages에 배포합니다.  
- README, LICENSE, `.gitignore`만 변경하면 자동 배포가 실행되지 않습니다.  
- GitHub Actions에서 워크플로를 수동으로 실행할 수도 있습니다.  

## 테마

이 블로그는 [Chirpy Jekyll Theme](https://github.com/cotes2020/jekyll-theme-chirpy)를 기반으로 만들었습니다.  

테마의 사용법과 설정 방법은 [Chirpy Wiki](https://github.com/cotes2020/jekyll-theme-chirpy/wiki)를 참고하세요.
