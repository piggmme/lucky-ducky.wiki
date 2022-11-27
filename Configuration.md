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

## 절대 경로 설정

```js
const config = {
  // ...
  kit: {
    // ...
    alias: {
      '@': path.resolve('./src')
    }
  }
};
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

## Deploy

- 참고 : https://tobegood.tistory.com/entry/Vercel%EB%A1%9C-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0-feat-react

1. [vercel](https://vercel.com/new) 로그인

2. Import Git Repository - 배포하고 싶은 레포 연결하기

3. root directory 는 src 파일이 있는 상위 폴더로 선택하기

4. Build and Output Settings - Build command 를 `npm run build` 로 설정

5. 앞으로 Main 브랜치에 머지하면 자동으로 vercel이 배포
