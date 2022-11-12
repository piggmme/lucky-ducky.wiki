## Sveltekit with TS

```
npm create svelte@latest .  

✔ Where should we create your project?
  (leave blank to use current directory) … 
✔ Directory not empty. Continue? … yes
✔ Which Svelte app template? › Skeleton project
✔ Add type checking with TypeScript? › Yes, using TypeScript syntax
✔ Add ESLint for code linting? … No / Yes
✔ Add Prettier for code formatting? … No / Yes
✔ Add Playwright for browser testing? … No / Yes
```

## SCSS

```
npm i -D sass
```

## Git flow

### 설치 및 초기 설정

```
brew install git-flow-avh
git flow init
```

### 브랜치 네이밍

- 케밥케이스 사용
- 예시
```
feature/{페이지}-{기능}
```

## Convention

### Commit

- commit 메시지 예시
```
feat: 기능 추가 제목 #{n}

- 1번 기능 
- 2번 기능
```

- commit 메시지 타입
```
feat - 기능 추가
conf - 환경 설정
docs - 문서 작성
style - 코드 포멧팅
fix - 버그 수정
refactor - 리팩토링
build - 빌드
perf - 성능 개선
chore - 기타
```

## PR 템플릿

https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository

```
## 개요


## 작업 사항


## 주의 사항


## 기타

```

## Directory Architecture

```
├── components
│   ├── parts # 공통 컴포넌트
│   ├── layout # 공통 레이아웃
│   ├── feature # 기능별 컴포넌트 폴더
│   └── ... another components
└── utils
```

## VSC Extension

- Git lens
- Git Graph
- Svelte for VS Code
- Material Icon Theme
- SCSS Formatter