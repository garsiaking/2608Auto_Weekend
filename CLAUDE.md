# CLAUDE.md — 브랜딩 제안서 PPT 제작 파이프라인

이 저장소는 **브랜딩 제안서 슬라이드를 마크다운으로 작성**하고, **Marp CLI**로 PPTX/PDF/HTML을 빌드하는 파이프라인입니다. 슬라이드 원본은 항상 마크다운(`slides/proposal.md`)이며, PPTX는 빌드 산출물일 뿐이므로 **PPTX 파일을 직접 편집하지 않습니다.**

## 기술 스택

- **Marp CLI** (`@marp-team/marp-cli`): 마크다운 → 슬라이드(PPTX/PDF/HTML) 변환
- 커스텀 CSS 테마(`themes/branding.css`)로 브랜드 컬러/폰트/레이아웃 반영

## 디렉토리 구조

```
CLAUDE.md
package.json
slides/
  proposal.md       # 메인 제안서 슬라이드 소스 (마크다운, --- 로 슬라이드 구분)
themes/
  branding.css       # 커스텀 Marp 테마 (컬러/폰트/표지·섹션·인용 레이아웃)
assets/
  (로고, 무드보드, 목업 이미지 등 슬라이드 삽입 리소스)
dist/                # 빌드 산출물 (git 미추적)
  proposal.pptx
  proposal.pdf
  proposal.html
```

## 설치

```
npm install
```

## 빌드 명령

| 명령 | 결과물 |
|---|---|
| `npm run build:pptx` | `dist/proposal.pptx` |
| `npm run build:pdf` | `dist/proposal.pdf` |
| `npm run build:html` | `dist/proposal.html` |
| `npm run build` | 위 세 가지 모두 |
| `npm run watch` | 저장 시 자동 리빌드되는 HTML 실시간 미리보기 |

PPTX가 최종 납품 포맷이므로, 클라이언트 전달 전 `npm run build:pptx` 결과를 PowerPoint/한컴오피스 등에서 열어 레이아웃이 깨지지 않는지 확인합니다.

## 슬라이드 작성 규칙

- 모든 슬라이드는 `slides/proposal.md` 한 파일에 `---` 구분자로 순서대로 작성합니다.
- 파일 상단 프런트매터는 `marp: true`, `theme: branding`, `paginate: true`, `size: 16:9` 를 유지합니다.
- 슬라이드별로 아래 커스텀 클래스를 주석으로 지정해 테마 스타일을 적용합니다.
  - `<!-- _class: cover -->` — 표지/마무리 슬라이드
  - `<!-- _class: section -->` — 챕터 구분 슬라이드
  - `<!-- _class: quote -->` — 슬로건/핵심 카피 강조 슬라이드
- 이미지는 `assets/`에 넣고 상대경로(`../assets/파일명`)로 참조합니다. 로컬 이미지를 쓰므로 빌드 시 반드시 `--allow-local-files` 옵션이 필요합니다 (스크립트에 이미 포함됨).
- 표지/마무리 슬라이드처럼 페이지 번호·푸터가 필요 없는 슬라이드는 `<!-- _paginate: false -->`, `<!-- _footer: '' -->`를 함께 사용합니다.

## 브랜딩 제안서 표준 구성 (섹션 가이드)

새 제안서를 만들 때 아래 순서를 기본 템플릿으로 사용하고, 프로젝트 특성에 맞게 섹션을 추가/삭제합니다. 현재 `slides/proposal.md`가 이 구조로 채워진 템플릿입니다.

1. 표지 (Cover)
2. 목차 (Agenda)
3. 프로젝트 배경 및 목적
4. 브랜드 현황 분석 (Brand Audit)
5. 시장/경쟁사 분석
6. 문제 정의 (Key Issues)
7. 브랜드 전략 방향 (Strategy)
8. 브랜드 컨셉 (Concept) + 슬로건 강조 슬라이드
9. 톤앤매너 (Tone & Manner)
10. 비주얼 아이덴티티 가이드 (로고 / 컬러 / 타이포그래피)
11. 적용 예시 (Application Mockups)
12. 실행 일정 및 예산 (Timeline & Budget)
13. 기대 효과 (Expected Impact)
14. 마무리 (Thank You / 연락처)

## 테마 커스터마이징

`themes/branding.css`의 `:root` 변수(`--brand-primary`, `--brand-accent`, `--brand-sub`, `--brand-font` 등)만 교체하면 클라이언트별 브랜드 컬러/폰트를 반영한 새 제안서를 만들 수 있습니다. 레이아웃 구조(표지/섹션/인용 클래스)는 그대로 재사용합니다.

## 새 제안서를 만들 때

1. `slides/proposal.md`를 복사해 클라이언트별 파일로 관리하거나, 기존 파일을 클라이언트 내용으로 교체합니다.
2. `themes/branding.css`의 브랜드 컬러 변수를 클라이언트 가이드에 맞게 수정합니다.
3. `assets/`에 로고·무드보드·목업 이미지를 추가하고 마크다운에서 참조합니다.
4. `npm run watch`로 실시간 확인하며 내용을 채웁니다.
5. 완료되면 `npm run build`로 PPTX/PDF/HTML을 모두 생성합니다.

## 참고

- Marp 공식 문서: https://marp.app
- Marp 디렉티브(클래스, 배경 이미지 `![bg]` 등) 문법: https://marpit.marp.app/directives
