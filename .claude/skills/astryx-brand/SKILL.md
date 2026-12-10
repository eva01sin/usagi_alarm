---
name: astryx-brand
description: 개인 프로젝트의 기본 디자인 시스템인 Meta의 Astryx(React 19+, StyleX 기반 오픈소스) 사용 규칙. 개인 프로젝트에서 화면(UI)을 만들거나 수정하거나 검토할 때, 컴포넌트·테마·색상·레이아웃 기준이 필요할 때 사용한다. React가 아니거나 다른 디자인 시스템을 쓰는 프로젝트, 회사 프로젝트에서는 사용하지 않는다.
---

# Astryx 브랜드 가이드 (개인 프로젝트 기본값)

개인 프로젝트의 화면은 기본적으로 Astryx로 만든다. 값(색상 코드, 크기)을 이 문서에 복사해 두지 않고 **Astryx의 컴포넌트·테마·CLI 문서를 단일 기준**으로 삼는다. 문서가 바뀌어도 이 스킬이 낡지 않게 하기 위함이다.

- 출처: https://github.com/facebook/astryx (MIT, 2026-11-30 확인). 공식 문서 https://astryx.atmeta.com
- 조사 시점에 Beta이고 버전이 바뀔 수 있다. 이 문서와 설치된 버전의 문서가 다르면 **설치된 버전의 문서(CLI 출력)를 우선**하고 차이를 보고한다.
- 이름 철자는 `Astryx`다(`Asteryx` 아님). 패키지 범위는 `@astryxdesign/*`다.

## 적용 조건

- 대상이 **React 19 이상** 프로젝트일 때만 적용한다. 프로젝트 CLAUDE.md에 다른 디자인 시스템이 정해져 있으면 그것을 따르고 이 스킬은 쓰지 않는다.
- 이미 Astryx가 설치된 프로젝트는 설치 단계를 건너뛰고 아래 "작업 규칙"만 따른다.

## 처음 도입할 때

공식 시작 절차는 다음과 같다(패키지 매니저는 프로젝트가 쓰는 것을 따른다).

```bash
npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex
npm install -D @astryxdesign/cli
npx @astryxdesign/cli init
```

- 기본 테마는 `@astryxdesign/theme-neutral`로 시작한다. 다른 테마(butter, chocolate, matcha, stone, gothic, y2k)는 사용자가 요청할 때만 바꾼다.
- `init`은 질문 없이 시작 안내를 출력하고 Astryx 사용 안내를 프로젝트의 `AGENTS.md`/`CLAUDE.md`에 **저장한다.** 기존 파일을 바꾸므로 실행 전에 변경 내용을 사용자에게 알리고, 실행 후 `git diff`로 확인한다.
- 스타일은 미리 빌드된 CSS를 import하고 테마 provider를 두는 방식이며 빌드 플러그인은 필요 없다. Next.js·Vite·Tailwind·CDN별 설정은 `@astryxdesign/core`의 README(Quick Start)를 따른다.

## 작업 규칙

1. **추측하지 말고 CLI로 확인한다.** 컴포넌트를 쓰기 전에 `astryx component --list`와 해당 컴포넌트 문서(`astryx docs ...`)를 읽고 props와 조합 방식을 확인한다. 프로젝트에 `astryx` 스크립트가 없으면 `node node_modules/@astryxdesign/cli/clients/cli/bin/astryx.mjs`로 호출한다.
2. **Astryx 컴포넌트를 먼저 쓴다.** 버튼·입력창·테이블·모달 등을 직접 만들지 않는다. 없는 것만 Astryx 컴포넌트를 조합해 만든다.
3. **테마는 CSS 사용자 지정 속성(변수)으로 바꾼다.** 컴포넌트를 감싸거나 복사해 고치지 않는다. 임의 색상 코드를 컴포넌트 코드에 직접 쓰지 않는다.
4. **스타일 덮어쓰기는 `className`으로 한다.** 프로젝트가 이미 쓰는 방식(Tailwind, CSS 모듈, 일반 CSS)을 따르고 새 스타일 라이브러리를 들이지 않는다.
5. **깊은 수정이 필요하면** 컴포넌트를 소스째 프로젝트로 꺼내는 swizzle 기능을 쓰고, 꺼냈다는 사실을 기록한다.
6. **다크 모드와 접근성은 컴포넌트가 제공하는 것을 그대로 쓴다.** 이를 해치는 인라인 스타일을 넣지 않는다.
7. **패턴을 참고한다.** 테이블 페이지, 상세 페이지 레이아웃, 폼 위저드, 내비게이션 같은 화면은 Astryx의 Patterns 문서를 먼저 본다.

## 검증 기준 (verifier용)

- 임의 색상 코드·픽셀 값이 컴포넌트에 직접 들어가지 않았는가(테마 변수 사용).
- 직접 만든 버튼·입력창 등이 Astryx 컴포넌트로 대체 가능한 것은 아닌가.
- 실행한 화면에서 라이트·다크 모두 깨지지 않는가. 실행하지 못했다면 "미실행"으로 적는다.
- `init`이나 swizzle로 바뀐 파일이 보고에 포함됐는가.

## 아직 정하지 않은 것

- 개인 프로젝트만의 로고, 고유 색상, 글꼴 규칙은 없다. 정해지면 이 절 아래에 `references/`로 추가한다.
- 실제 프로젝트에 적용해 본 시험은 하지 않았다. 처음 적용할 때 이 스킬의 설치 절차와 명령이 맞는지 확인하고 고친다.
