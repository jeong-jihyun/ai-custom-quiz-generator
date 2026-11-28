# PRJ-0035 AI 맞춤 문제 출제 서비스 · 모바일 산출물

## 구성
- `docs/PRJ-0035_UI-설계서_v1.0.docx`
- `docs/PRJ-0035_기능정의서_v1.0.docx`
- `docs/PRJ-0035_API-설계서_v1.0.docx`
- `docs/PRJ-0035_디자인-시스템_v1.0.docx`
- `docs/모바일 인터랙티브 프로토타입 디자인 시안용.html`
- `docs/mobile_preview.png`

## 실행
HTML 파일을 모바일 또는 데스크톱 브라우저에서 열면 됩니다. 외부 패키지 설치가 필요하지 않습니다.

## 기존 엔진과의 관계
기존 Python 모듈 `quizgen.bank`, `quizgen.select`, `quizgen.param`, `quizgen.render`, `quizgen.grade`의 기능을 모바일 메뉴·업무 흐름에 매핑했습니다. HTML은 프론트엔드 컨셉 시안이며 실제 Python API와 연결된 운영 앱은 아닙니다. AI 제공자 연결, 계정, 서버 저장은 후속 구현 범위입니다.

## 미리보기
`mobile_preview.png`는 주요 모바일 화면의 정적 미리보기입니다.
