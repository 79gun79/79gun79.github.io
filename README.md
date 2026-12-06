# GunBlog

개발하며 배우고 정리한 내용을 기록하는 이재건의 IT 블로그입니다. 웹 개발 기초부터 JavaScript, TypeScript, React, 알고리즘과 기술 면접 준비까지 공부한 내용을 글로 남깁니다.

**블로그:** [https://79gun79.github.io](https://79gun79.github.io)

## 사용 기술

- [Jekyll](https://jekyllrb.com/)로 정적 사이트를 생성하고 [Chirpy 테마](https://github.com/cotes2020/jekyll-theme-chirpy)를 사용합니다.
- 테마의 JavaScript 자산은 Rollup과 Babel로 빌드합니다.
- GitHub Actions에서 사이트를 빌드해 GitHub Pages에 배포합니다.

## 로컬에서 실행하기

Ruby와 Bundler가 설치된 환경에서 다음 명령을 실행합니다. GitHub Actions에서는 Ruby 3.3을 사용합니다.

```bash
bundle install
bundle exec jekyll serve
```

실행 후 `http://localhost:4000`에서 블로그를 확인할 수 있습니다. 테마의 JavaScript를 수정해 다시 빌드할 때는 Node.js 환경에서 `npm install` 후 `npm run build:js`를 실행합니다.

## 글 작성하기

글은 `_posts` 디렉터리에 `YYYY-MM-DD-제목.md` 형식으로 작성합니다. 파일 맨 위에 제목, 작성일, 카테고리, 태그를 지정할 수 있습니다.

```yaml
---
title: "글 제목"
date: 2025-03-04 15:43:00 +0900
categories: [카테고리]
tags: [태그]
---
```

사이트 이름, 주소, 언어 등은 `_config.yml`에서 설정합니다.

## 배포

`main` 또는 `master` 브랜치에 블로그 소스를 푸시하면 [GitHub Actions 배포 워크플로](.github/workflows/pages-deploy.yml)가 Jekyll 사이트를 빌드하고 GitHub Pages에 배포합니다. README, LICENSE, `.gitignore`만 변경한 경우에는 자동 배포가 실행되지 않습니다. 워크플로는 GitHub Actions에서 수동으로 실행할 수도 있습니다.

## 테마

이 블로그는 [Chirpy Jekyll Theme](https://github.com/cotes2020/jekyll-theme-chirpy)를 기반으로 만들었습니다. 테마의 사용법과 설정 방법은 [Chirpy Wiki](https://github.com/cotes2020/jekyll-theme-chirpy/wiki)를 참고하세요.
