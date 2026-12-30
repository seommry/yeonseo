# RE:CORD — Design System & UI Rules

> Digital Record Archive · MVP S01–S06  
> **최종 확정 시안: B안 — Album Editorial (S01 홈)**  
> 기준 소스: 프로젝트의 현재 index.html 및 style.css, PRD.md, reference.md, structure.md, wireframe.html.  
> 범위: 실제 구현된 S01의 시각 규칙을 확정 기록한다. S02–S06의 기존 설계 규칙은 보존하되 아직 구현·검증되지 않은 것으로 구분한다.

## 0. 문서 적용 기준

| 구분 | 의미 |
|---|---|
| [확정·구현] | 사용자가 확정한 B안에서 실제 적용되는 값·구조. CSS 선언과 HTML을 기준으로 확인. |
| [확정·설계] | 이전에 확정한 UX·정보 구조 또는 원칙. 실제 인터랙션 구현과는 별개. |
| [미적용] | 기존 design.md의 S02–S06 확장 규칙 또는 S01 미사용 값. 실화면 승인이나 구현 검증을 의미하지 않음. |
| [추출 토큰] | B안에 하드코딩된 실제 값을 재사용 가능한 CSS 변수 이름으로 문서화. 변수명은 새 제안이며 아직 CSS에 적용하지 않음. |

- 현재 index.html에는 비교용 A/B/C 화면이 모두 존재한다. 앞으로 참조할 디자인은 `.variant--b` 및 해당 공통 CSS로 한정한다. A/C 전용 스타일과 비교 보드 요소는 제품 디자인 규칙에 포함하지 않는다.
- HTML 내부 미리보기용 CSS와 별도 style.css가 완전히 동일함을 확인하였다.
- 실제 코드의 정적 분석 결과이며 브라우저 렌더링, 사용자 테스트 및 기능 동작 검증은 진행하지 않았다.
- 현재 화면 파일 및 기존 와이어프레임을 변경하지 않는다.

## 1. Design Principles

| 원칙 | 확정 디자인 규칙 |
|---|---|
| Analog | LP·CD의 물리적 형태, 케이스 힌지와 디스크 중심부를 실제 음반을 소장하는 경험으로 표현한다. |
| Archive | 플레이리스트명, 개인 기록, 대표 커버, 수록곡이 서비스의 중심이다. 재생 기능은 추가하지 않는다. |
| Immersive | 앨범 아트를 배경과 음반 오브제로 활용하며 S02에서는 스택/그리드 탐색을 유지한다. |
| Minimal | 블랙·다크 그레이 UI 위에 네온 옐로우를 브랜드, 주요 CTA, 선택 상태에 제한한다. 일반 UI는 평면적으로 유지한다. |
| Album Editorial | B안의 핵심: 앨범 아트가 온전히 드러나는 북릿과 반투명 디스크, 앨범 아트 배경 위 LP 오브제로 구성한다. |
| 일관성과 가독성 | 동일 행동에는 동일 컴포넌트 규격을 사용한다. 정보 표시·CTA·조작 영역의 위계를 유지한다. |

S01의 기존 정보 구조는 다음 순서로 유지한다: 상단 앱바 → 화면 제목/설명 → 최근 저장 컬렉션 → 최근 플레이리스트 3열 → 새 플레이리스트 → 하단 내비게이션. 상태·예외 및 나머지 화면의 UX는 기존 PRD와 structure.md를 따른다.

## 2. 기존 design.md와 실제 B안의 변경점

| 항목 | 기존 디자인 규칙 / 이전 표현 | 확정 B안 실제 CSS·HTML | 처리 |
|---|---|---|---|
| 디자인 기준 | 블랙·네온 옐로우 방향, 세부값 제안 | B안 Album Editorial 선택 | B안 기준 확정 |
| 앱바 브랜드 | 24px / 28px, 디스크 24px | `--home-brand-size:20px`, `--home-brand-line:24px`, `--home-brand-disc-size:20px` | 실제 적용값 기록. 이전 공통 Brand 24px 선언은 미사용으로 보존 |
| 최근 플레이리스트 제목 | 최대 2줄, 이전 구현에서 2줄 높이(40px) 강제 | 14px/20px, 최소 1줄 20px·최대 2줄, 곡 수와 4px | 실제 적용값 기록 |
| 홈 주요 카드 배경 | Surface #151515 | B안은 Surface Raised #202020 | 확정 |
| 홈 앨범 아트 | LP와 136px 커버 중심 | 동일 크기 + 앨범 아트 배경 불투명도 45%, 검정 반투명 오버레이, 정면 커버 | B안 레이어 규칙 기록 |
| CD 케이스 | 각진 케이스, 앨범 아트 중심 | 북릿 100% 표시, 디스크 투명 배경, 디스크 아트 18%, 원형 광택 및 반사 | B안 재질 규칙 기록 |
| 주요 CTA | 주요 행동 1개 강조, 기존 와이어에서 두 CTA 동일 | 컬렉션 열기 Primary(네온), 새 플레이리스트 Secondary(아웃라인), 중앙 추가 Accent | 역할 확정 |
| 홈 보조 텍스트 | 산세리프, 설명과 메타 정보 | 홈 설명 14px/20px/400, Feature 설명 및 곡 수 12px/18px/400 | 실제 타이포그래피 기록 |
| 섹션 전체 보기 | Text action 44px | 컬러 #A0A0A0, 12px/18px/600, 우측 16px 화살표, 간격 4px, 좌우 8px | 상세 규격 기록 |
| 포커스 | 2px 강조 테두리 | 2px Accent outline, 2px offset | CSS 선언 확인; 동작 미검증 |
| 그리드 | 6열 시스템 및 CD 3열 | S01은 실제 3열 CSS Grid, 6열 기반은 전체 화면 확장 기준에 남김 | 실제와 계획 구분 |
| 이미지 처리 | 1:1 cover, 권리 확인 이미지 | 3×3 정사각형 원본 이미지 시트, CSS 배경 위치로 분리 | 실제 적용 방식 기록 |
| 반응형/안전영역 | 가변 높이·안전영역 적용 원칙 | 비교 프레임 기본 390×900px, 440px 이하 높이 조정, 355px 이하 로고·오브제 위치 조정; safe-area 처리 미구현 | 실제와 미적용 구분 |
| 상태·모션 | pressed/disabled/선택/오류 및 스택 전환 토큰 | S01 정적 화면에는 현재 홈 강조와 포커스만 표시/정의; 동작 및 JavaScript 없음 | S02–S06 및 상태 정책 미적용 |

## 3. Color

[확정·구현] B안의 기본 팔레트 및 실제 사용 역할.

| 토큰 | HEX | 사용처 |
|---|---|---|
| --color-bg | #090909 | 화면 바탕, 음반 영역, 브랜드 홀 |
| --color-surface | #151515 | 앱바 아이콘·하단 내비게이션·Secondary CTA |
| --color-border | #303030 | 일반 구분선 및 카드 외곽선 |
| --color-text | #F6F6F2 | 주요 텍스트 |
| --color-text-secondary | #A0A0A0 | 설명·곡 수·비활성 탭·전체 보기 |
| --color-accent | #E5FF39 | 로고 디스크·콜론, Primary CTA, 현재 홈, 중앙 추가 |
| --color-on-accent | #090909 | Accent 위의 텍스트·아이콘 |
| --color-control-border | #666666 | 조작 요소 테두리, LP 경계 |
| --color-surface-raised | #202020 | B안 홈 주요 컬렉션 카드, CD 케이스 바탕 |
| --color-placeholder | #252525 | 이미지 배경 |
| --color-case-edge | #D6D6D655 | 케이스 및 커버 외곽 |
| --color-disc-hole | #090909 | 디스크 중앙 홀 |

[미적용] 다음 색상 선언은 현재 CSS에 존재하지만 S01 B안의 확정 표시 상태에는 사용되지 않는다. 후속 화면의 검증 때 활용 여부를 확인한다.

| 토큰 | HEX | 기존 예정 역할 |
|---|---|---|
| --color-accent-pressed | #C9E52B | CTA 눌림 |
| --color-selected-bg | #242A13 | 선택 상태 배경 |
| --color-disabled-bg | #292929 | 비활성 배경 |
| --color-disabled-text | #828282 | 비활성 텍스트 |
| --color-error | #FF8A8A | 오류·삭제 |
| --color-error-bg | #301C1C | 오류 안내 배경 |
| --color-success | #E5FF39 | 완료 체크 |

Accent 위에는 어두운 텍스트를 사용한다. 텍스트는 이미지와 분리하여 가독성을 확보한다. 색상만으로 상태를 전달하지 않는 원칙을 유지한다. 정상 텍스트 대비 및 컨트롤 대비 목표는 기존 제안(4.5:1, 3:1)으로 유지하되 실제 대비/접근성 검증은 별도 수행한다.

## 4. Typography

기본 글꼴: `--font-sans: "Pretendard", "Inter", "Noto Sans KR", Arial, sans-serif`. 모노스페이스는 메타데이터·순서용 계획값으로 유지. 웹 폰트는 현재 로딩하지 않으며 환경별 대체 글꼴을 사용한다.

| 스타일 | 실제 크기 / 행간 | 굵기 | 자간 | 적용 |
|---|---|---|---|---|
| App bar brand | 20px / 24px | 800 | -0.8px | 확정·구현 |
| Display | 32px / 40px | 800 | -1px | S01 제목 |
| Home subtitle | 14px / 20px | 400 | 기본 | S01 부제 |
| Section | 18px / 26px | 700 | -0.2px | 주요 카드 제목, 최근 플레이리스트 |
| Label | 14px / 20px | 600 | 기본 | 앨범명 |
| Caption | 12px / 18px | 400 | 기본 | 메타, 카드 설명, 곡 수 |
| Text action | 12px / 18px | 600 | 기본 | 전체 보기 |
| Button | 14px / 20px | 700 | 기본 | 주요/보조 CTA |
| Navigation | 12px / 16px | 기본 600, 선택 700 | 기본 | 홈·컬렉션 탭 |
| Body | 16px / 24px | 400 | 기본 | 상속 기본값 |

기존 미적용 스타일: Page title 28px/36px/700/-0.6px, Detail 24px/32px/700/-0.4px, Mono 12px/18px/500. CSS의 `--type-brand-size:24px`, `--type-brand-line:28px`는 기존 공통 선언이지만 앱바의 실제 규격은 20px/24px 로컬 변수이다. 355px 이하의 비교 프레임 미디어 쿼리에서는 브랜드 텍스트 18px를 사용한다.

앨범명은 최소 20px(한 줄), 최대 두 줄까지 줄바꿈한 후 생략한다. 곡 수는 실제 제목 높이 아래 4px 간격으로 표시한다. 제목이 한 줄이라고 해서 빈 두 번째 줄을 예약하지 않는다.

## 5. Layout & Grid / Spacing

| 항목 | 확정·구현 규격 |
|---|---|
| 기준 프레임 | 390 × 900px; 비교 프레임 최대 폭 390px |
| 화면 좌우 여백 | 20px |
| 본문 상하 패딩 | 24px |
| 콘텐츠 가용폭 | 350px (스크롤바 및 실제 폭에 따라 달라질 수 있음) |
| 앱바 | 높이 64px, 하단 1px 테두리 |
| 하단 내비게이션 | 높이 72px, 상하 8px, 좌우 20px, 3영역 균등 |
| 본문 | flex: 1, min-height: 0, overflow-y: auto. 앱바 및 하단 내비게이션은 본문 스크롤 밖 |
| CD 그리드 | repeat(3, minmax(0, 1fr)), 열 12px / 행 24px, 기준 카드 폭 약 108.67px |
| 제목과 설명 | 4px |
| 제목 그룹과 주요 카드 | 24px |
| 주요 카드 내부 | 16px 패딩 |
| 음반 이미지 → 정보 → CTA | 이미지 아래 12px; 정보 행 간 4px; 정보 아래 12px |
| 최근 섹션 | 주요 카드 아래 24px; 섹션 제목 아래 12px |
| CD 카드 | 커버→제목 8px; 제목→곡 수 4px |
| 새 플레이리스트 | CD 그리드 아래 24px |
| 주요 버튼 | 최소 48px, 세로 8px/가로 16px, 아이콘 간격 8px |

기존 4px 기반 스케일: 0, 4, 8, 12, 16, 20, 24, 32, 40, 48px. 0~24px은 현재 S01 공통 규격 및 컴포넌트에 사용하고, 큰 간격 및 나머지 화면 규격은 기존 토큰에 유지한다. 비교 보드용 여백은 제품 규칙이 아니다.

[미적용] 전체 화면 6열/12px 거터 기본 그리드, 커버 선택 5열/8px, 하단 저장 영역 72px 및 실제 모바일 safe-area는 기존 계획값이다. S01은 자체 3열 그리드를 구현하였다. 440px 이하에서는 비교 프레임의 높이를 min(900px, 100svh), 최소 650px로 처리하며, 355px 이하에서 브랜드 및 음반 위치를 조정한다. 이는 현재 비교 미리보기 규칙이지 전체 반응형 정책의 확정은 아니다.

## 6. Border & Radius / Shadow

| 토큰 | 값 | 실제 S01 역할 |
|---|---|---|
| --border-thin | 1px | 카드, 버튼 및 내비게이션 구분선 |
| --border-selected | 2px | 포커스 outline |
| --focus-offset | 2px | 포커스 outline offset |
| --radius-none | 0px | 앨범 슬리브 |
| --radius-case | 3px | CD 케이스 |
| --radius-sm | 4px | B안 음반 이미지 영역 |
| --radius-md | 8px | 버튼 및 앱바 아이콘 |
| --radius-lg | 12px | 홈 주요 카드 |
| --radius-circle | 999px | 로고 디스크, LP·CD 원형, 생성 버튼 |
| --shadow-none | none | 일반 CTA |
| --shadow-media | 0px 6px 16px #00000066 | 슬리브, LP, CD 케이스 |
| --shadow-case-inset | inset 0px 0px 0px 1px #FFFFFF26 | 케이스 안쪽 경계 |
| --shadow-spine | 0px 3px 8px #00000080 | 미적용, S02 스택 후보 |

일반 UI에 그림자와 네온 광택을 추가하지 않는다. CD·LP의 광택과 홈 배경 오버레이는 음악 오브제/이미지 영역으로만 제한한다.

## 7. Components — 최종 B안 S01 실제 구조

HTML 클래스 및 계층을 재사용 구조로 정리한다. 아래 표의 규격은 현재 코드에 적용되어 있다.

### 7.1 App Bar / Brand / Navigation

| 컴포넌트 | 구조 및 실제 규격 |
|---|---|
| AppBar | `.appbar > .brand + .bar-actions`; 높이 64px, 좌우 20px, 간격 8px, 아래 1px 구분선 |
| Brand | `.brand > .brand-disc + span > .brand-accent`; 글자 20px/24px, 800, -0.8px; 디스크 20×20px, 홀 8px, 간격 8px; 디스크·콜론 Accent |
| IconButton | `.icon-button > .icon`; 44×44px, 아이콘 24×24px, Surface, Control Border 1px, radius 8px |
| BottomNav | `.bottom-nav > .nav-item + .nav-add + .nav-item`; 72px, 3등분, 상하 8px/좌우 20px |
| NavItem | 가용폭, 최소 44px, 아이콘 24px, 라벨 12px/16px, 간격 4px; 현재 홈 Accent/700, 기타 Secondary/600 |
| NavAdd | 48×48px 원형, Accent 배경/On Accent 아이콘 24px, 접근 가능한 이름 '새 플레이리스트' |

### 7.2 Button / Text Action

| 컴포넌트 | 실제 규격 | S01 사용처 |
|---|---|---|
| .button--primary | 가용폭, 최소 48px, radius 8px, 세로 8px/가로 16px, 14px/20px/700, 아이콘 20px·간격 8px, Accent/On Accent | 컬렉션 열기, 화살표 우측 |
| .button--secondary | Primary와 동일 규격, Surface/Text, Control Border 1px | 새 플레이리스트, + 좌측 |
| .text-action | 최소 높이 44px, 좌우 8px, 12px/18px/600, Secondary, 아이콘 16px, 간격 4px | 전체 보기 |
| focus-visible | 2px Accent outline, offset 2px | 버튼 공통 CSS |

버튼은 HTML의 정적 UI로 구현되어 있으며 실제 이동, 저장 및 클릭 기능은 구현되어 있지 않다. 기존 PRD에 없는 동작을 추가하지 않는다.

### 7.3 Home Feature — Album Editorial

계층: `.feature > .feature-media + .feature-info + .button--primary`.

| 요소 | B안 실제 규격 |
|---|---|
| .feature | 가용폭 350px, Surface Raised #202020, Border 1px, radius 12px, 패딩 16px |
| .feature-media | 높이 176px, BG #090909, radius 4px, overflow hidden, 아래 간격 12px |
| .media-backdrop | 동일 앨범 아트, 폭 100%의 정사각형, 좌측 0px·상단 50% 후 translateY(-50%), 불투명도 45% |
| 이미지 오버레이 | `.feature-media::after`, 전체 영역, linear-gradient(90deg,#09090980,#09090900 46%,#09090966), z-index 1 |
| .vinyl | 152×152px, top 12px, left calc(50% - 5px), Control Border 1px, radial groove/conic reflection, Media Shadow, z-index 2 |
| .vinyl-label | 48×48px 원형 이미지; 중앙 홀 7px |
| .sleeve | 136×136px, top 20px, left calc(50% - 83px), 회전 0deg, Case Edge 1px, Media Shadow, z-index 3 |
| .feature-info | grid gap 4px, 아래 12px; 최근 저장한 컬렉션 Caption → 플레이리스트명 Section → 개인 기록 Caption |
| Primary CTA | 전체 폭 48px 이상, Accent, 카드 맨 아래 |

이미지 배경 → 어두운 오버레이 → LP → 정면 커버 순으로 겹친다. 텍스트는 .feature-info에서 이미지 밖에 표시한다. 355px 이하에서는 sleeve left calc(50% - 88px), vinyl left calc(50% - 24px)로 조정한다.

### 7.4 Album Grid / Jewel Card — Album Editorial

계층: `.album-grid > .album > .album-card > .jewel + .album-name + .album-meta`.
Jewel 내부: `.booklet + .disc(.disc-art + .disc-shine + .disc-hole) + .case-hinge + .case-reflection`.

| 요소 | B안 실제 규격 |
|---|---|
| Album Grid | 3열, 열 12px/행 24px, 목록 마커 없음 |
| Album Card | width 100%, 버튼 전체, 좌측 정렬, column flex, 접근 가능한 이름에 앨범명과 곡 수 포함 |
| .jewel | 1:1 비율, Case Edge 1px, radius 3px, Surface Raised, Media Shadow + Case Inset |
| .booklet | inset 3px 3px 3px 10px, 앨범 아트 불투명도 100% |
| .disc | left 12%, right 4%, top/bottom 8%, 투명 원형, 1px #FFFFFF66 테두리 |
| .disc-art | 디스크 면 전체, 앨범 아트 18% 불투명도 |
| .disc-shine | 반복 원형 선 및 conic-gradient 반사 효과(정확한 값은 9절 추출 토큰) |
| .disc-hole | 12×12px, center, BG, 2px #D6D6D699 outline, 5px 반투명 링 #FFFFFF22 |
| .case-hinge | 좌측 8px, 세로 전체, 1px #D6D6D655, 반복선·재질 그라데이션 |
| .case-reflection | inset 3px, radius 2px, 1px #FFFFFF38, 은은한 대각선 반사 |
| .album-name | 14px/20px/600, 커버 아래 8px, 최소 20px, 최대 2줄 |
| .album-meta | 12px/18px/400, #A0A0A0, 제목 아래 4px |

B안의 차별점은 북릿의 전체 앨범 아트를 보존하면서 디스크 아트를 거의 투명하게 얹는 것이다. 앨범 자산을 별도로 네온색으로 변환하지 않는다. 동일 플레이리스트는 홈 주요 카드와 그리드에서 동일 이미지를 사용한다.

## 8. Image & Icon

- [확정·구현] 실제 원본은 3×3 정사각형 앨범 아트 시트(1254×1254px)로, `--art-sheet` 데이터 URL을 CSS에 포함하였다. `.art`는 background-size 300% 300%, no-repeat 및 각 앨범의 `--art-position`을 사용한다. S01 B안의 이미지 자산은 이 시트를 재사용한다.
- [확정·구현] 앨범 아트 위치: 밤 산책 0% 0%, Blue on Sunday 50% 0%, Red Velvet Hour 100% 0%, Soft Bloom 0% 50%, Electric Feel 50% 50%, Violet Dreams 100% 50%. 이는 예시 데이터이며 새 콘텐츠 제한이 아니다.
- [확정·구현] 단순 선형 SVG 아이콘; stroke 2px, 둥근 cap/join, fill none/currentColor. 16px(전체 보기), 20px(CTA), 24px(앱바와 하단 탭), 조작 영역 최소 44px.
- [미적용] 별도 이미지 파일 제공 정책, 이미지 오류/기본 커버는 확정하지 않는다. 향후 개별 커버 사용 시 1:1 및 object-fit:cover 기준을 따른다.
- 음반 재질 표현의 비율(%)·그라데이션 위치 등은 실제 구현에서 비례 단위를 사용한다. 일반 요소의 크기와 여백은 px로 정의한다.

## 9. CSS Design Tokens

### 9.1 현재 style.css 공통 토큰 선언

아래는 실제 파일의 :root 값을 보존한 것이다. 3~8절에 명시된 S01 적용값이 승인된 시각 기준이며, S02–S06 및 미사용 토큰은 이전 설계 후보로 유지한다. CSS 파일 자체를 바꾸지 않는다.


```css
:root {
  /* B안에서 사용한 기본 팔레트 */
  --color-bg: #090909;
  --color-surface: #151515;
  --color-border: #303030;
  --color-text: #F6F6F2;
  --color-text-secondary: #A0A0A0;
  --color-accent: #E5FF39;

  /* 시맨틱 색상: S01 사용 여부와 미적용 구분은 본문 참조 */
  --color-on-accent: #090909;
  --color-control-border: #666666;
  --color-surface-raised: #202020;
  --color-accent-pressed: #C9E52B;
  --color-selected-bg: #242A13;
  --color-disabled-bg: #292929;
  --color-disabled-text: #828282;
  --color-error: #FF8A8A;
  --color-error-bg: #301C1C;
  --color-success: var(--color-accent);
  --color-placeholder: #252525;
  --color-case-edge: #D6D6D655;
  --color-disc-hole: #090909;

  /* 실제 선언: S01 사용 스타일은 본문 참조. 나머지는 미적용 */
  --font-sans: "Pretendard", "Inter", "Noto Sans KR", Arial, sans-serif;
  --font-mono: ui-monospace, "SFMono-Regular", Consolas, monospace;
  --type-display-size: 32px; --type-display-line: 40px; --type-display-weight: 800; --type-display-tracking: -1px;
  --type-title-size: 28px; --type-title-line: 36px; --type-title-weight: 700; --type-title-tracking: -0.6px;
  --type-detail-size: 24px; --type-detail-line: 32px; --type-detail-weight: 700; --type-detail-tracking: -0.4px;
  --type-section-size: 18px; --type-section-line: 26px; --type-section-weight: 700; --type-section-tracking: -0.2px;
  --type-body-size: 16px; --type-body-line: 24px; --type-body-weight: 400; --type-body-tracking: 0px;
  --type-label-size: 14px; --type-label-line: 20px; --type-label-weight: 600; --type-label-tracking: 0px;
  --type-button-size: 14px; --type-button-line: 20px; --type-button-weight: 700; --type-button-tracking: 0px;
  --type-caption-size: 12px; --type-caption-line: 18px; --type-caption-weight: 400; --type-caption-tracking: 0px;
  --type-mono-size: 12px; --type-mono-line: 18px; --type-mono-weight: 500; --type-mono-tracking: 0px;
  --type-nav-size: 12px; --type-nav-line: 16px; --type-nav-weight: 600; --type-nav-tracking: 0px;
  /* 공통 과거 선언 24px/28px — 현재 앱바는 아래 .brand의 20px/24px를 사용 */
  --type-brand-size: 24px; --type-brand-line: 28px; --type-brand-weight: 800; --type-brand-tracking: -0.8px;

  /* 확정: 모바일 기준 프레임 및 CD 그리드 열 수 */
  --frame-width: 390px;
  --frame-height: 900px;
  --cd-grid-columns: 3;
  --cover-grid-columns: 5;

  /* 간격: S01 사용값 및 기존 확장 후보 */
  --space-0: 0px;
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;

  /* 레이아웃: 현행 선언 및 미적용 확장 후보 */
  --page-margin: var(--space-5);
  --page-content-width: calc(var(--frame-width) - 2 * var(--page-margin));
  --grid-columns: 6;
  --grid-gutter: var(--space-3);
  --grid-row-gap: var(--space-6);
  --cover-grid-gap: var(--space-2);
  --appbar-height: 64px;
  --bottom-nav-height: 72px;
  --action-bar-min-height: 72px;
  --page-padding-y: var(--space-6);
  --card-padding: var(--space-4);

  /* 테두리 / Radius: 현행 선언 및 미적용 확장 후보 */
  --border-thin: 1px;
  --border-selected: 2px;
  --radius-none: 0px;
  --radius-case: 3px;
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-circle: 999px;
  --focus-offset: 2px;

  /* Shadow: 현행 선언 및 미적용 확장 후보 */
  --shadow-none: none;
  --shadow-media: 0px 6px 16px #00000066;
  --shadow-spine: 0px 3px 8px #00000080;
  --shadow-case-inset: inset 0px 0px 0px 1px #FFFFFF26;

  /* 컴포넌트: S01 사용값 및 S02–S06 미적용 규격 */
  --touch-target: 44px;
  --button-height: 48px;
  --button-padding-x: var(--space-4);
  --icon-button-size: var(--touch-target);
  --nav-add-size: 48px;
  --input-height: 48px;
  --textarea-min-height: 96px;
  --field-padding: var(--space-3);
  --view-switch-height: 52px;
  --view-option-height: 44px;
  --hero-art-area-height: 176px;
  --hero-cover-size: 136px;
  --hero-disc-size: 152px;
  --cd-card-width-ref: calc((var(--page-content-width) - 2 * var(--grid-gutter)) / 3);
  --cover-choice-width-ref: calc((var(--page-content-width) - 4 * var(--cover-grid-gap)) / 5);
  --case-hinge-size-ref: 8px;
  --disc-hole-size-ref: 12px;
  --stack-height: 400px;
  --stack-item-step: 72px;
  --stack-spine-height: 26px;
  --stack-face-height: 56px;
  --stack-padding-x: var(--space-3);
  --stack-item-width-ref: calc(var(--page-content-width) - 2 * var(--stack-padding-x));
  --selected-cover-size: 64px;
  --track-row-min-height: 64px;
  --track-thumb-size: 44px;
  --track-edit-row-min-height: 72px;
  --track-edit-thumb-size: 40px;
  --detail-cover-size: 120px;
  --status-min-height: 48px;
  --empty-padding-y: var(--space-12);

  /* 아이콘: 현행 선언 및 미적용 확장 후보 */
  --icon-sm: 16px;
  --icon-md: 20px;
  --icon-lg: 24px;
  --icon-empty: 48px;
  --icon-stroke: 2px;

  /* 미적용: 기존 스택/뷰 모션 후보 */
  --motion-view: 180ms;
  --motion-stack: 260ms;
  --motion-ease: ease-out;
}
```

### 9.2 S01 로고의 실제 로컬 변수

다음은 현재 `.brand`에 이미 선언되어 사용되는 값이다. 전역 브랜드 24px 선언보다 실제 앱바의 이 값을 사용한다.

```css
.brand {
  --home-brand-size: 20px;
  --home-brand-line: 24px;
  --home-brand-disc-size: 20px;
}
```

### 9.3 B안 컴포넌트별 재사용 토큰 [추출 토큰]

아래 변수 이름은 문서에서 새롭게 추출한 이름이다. 값은 현재 B안의 CSS 하드코딩 값과 동일하며, **실제 화면 CSS에 추가하거나 교체하지 않았다.** 후속 화면에 같은 오브제를 사용할 때 재사용할 수 있다.

```css
:root {
  --home-feature-bg: var(--color-surface-raised);
  --home-feature-media-bg: var(--color-bg);
  --home-feature-media-radius: var(--radius-sm);
  --home-feature-info-gap: var(--space-1);
  --home-feature-content-gap: var(--space-3);
  --home-subtitle-size: var(--type-label-size);
  --home-subtitle-line: var(--type-label-line);
  --home-subtitle-weight: var(--type-body-weight);
  --text-action-size: var(--type-caption-size);
  --text-action-line: var(--type-caption-line);
  --text-action-weight: var(--type-label-weight);
  --text-action-icon-size: var(--icon-sm);
  --album-title-min-height: var(--type-label-line);
  --album-title-max-lines: 2;
  --album-title-gap: var(--space-2);
  --album-meta-gap: var(--space-1);
  --brand-hole-size: var(--space-2);
  --home-backdrop-opacity: 0.45;
  --home-backdrop-overlay: linear-gradient(90deg,#09090980,#09090900 46%,#09090966);
  --home-sleeve-top: 20px;
  --home-sleeve-left: calc(50% - 83px);
  --home-sleeve-rotation: 0deg;
  --home-vinyl-top: 12px;
  --home-vinyl-left: calc(50% - 5px);
  --home-vinyl-label-size: 48px;
  --home-vinyl-hole-size: 7px;
  --home-vinyl-groove: repeating-radial-gradient(circle at 50% 50%,#202020 0 1px,#0E0E0E 1px 3px,#161616 3px 4px);
  --home-vinyl-reflection: conic-gradient(from 20deg,#FFFFFF00,#FFFFFF1A,#FFFFFF00 35%,#FFFFFF00 65%,#FFFFFF22,#FFFFFF00);
  --cd-booklet-inset: 3px 3px 3px 10px;
  --cd-booklet-opacity: 1;
  --cd-disc-inset: 8% 4% 8% 12%;
  --cd-disc-bg: transparent;
  --cd-disc-border: #FFFFFF66;
  --cd-disc-art-opacity: 0.18;
  --cd-disc-shine: repeating-radial-gradient(circle,#FFFFFF00 0 3px,#FFFFFF13 3px 4px), conic-gradient(from 40deg,#FFFFFF44,#FFFFFF00 23%,#FFFFFF33 46%,#FFFFFF00 75%,#FFFFFF44);
  --cd-hole-outline: 2px solid #D6D6D699;
  --cd-hole-ring: 0 0 0 5px #FFFFFF22;
  --cd-hinge-fill: repeating-linear-gradient(0deg,#B0B0B022 0 2px,#09090944 2px 5px), linear-gradient(90deg,#080808,#D6D6D677,#151515);
  --cd-reflection-inset: 3px;
  --cd-reflection-radius: 2px;
  --cd-reflection-border: #FFFFFF38;
  --cd-reflection-fill: linear-gradient(140deg,#FFFFFF1A,#FFFFFF00 19%,#FFFFFF00 83%,#FFFFFF13);
}
```

색상값·픽셀 규격은 현행 CSS와 동일하고 비례 단위·불투명도는 원래 구현과 같게 보존하였다. 실제 코드는 여전히 기존 클래스·하드코딩 값으로 렌더링하므로 위 변수들은 후속 재사용 시 토큰화하는 기준으로만 사용한다. `--art-sheet` 데이터 URL은 실제 이미지 자산이므로 이 문서에 중복 삽입하지 않는다.

## 10. S02–S06 기존 디자인 규칙 보존 [미적용]

아래는 기존 design.md에 있던 나머지 화면 규격이다. B안에서 확정된 공통 팔레트·버튼·로고·CD 카드 등을 우선 재사용하되, 아래 신규 화면의 전용 규격과 동작은 실제 적용 전 검토한다. 기존 조건·상태는 PRD 및 structure.md를 따른다.

### Input / Textarea / Search [미적용]

| 요소 | 크기 | 여백 | 스타일 |
|---|---|---|---|
| 필드 라벨 | 14px/20px | 입력창과 8px | Text, 굵기 600 |
| Text input | 높이 48px, 가로 가용폭 | 좌우 12px | Surface, Control Border, radius 8px, Body |
| Textarea | 최소 높이 96px | 12px | Text input과 동일, 긴 내용에 가변 높이 |
| Search field | 높이 48px | 좌우 12px, 아이콘/텍스트 8px | 아이콘 20px, Body, 동일 테두리와 Radius |
| Helper / Error | 12px/18px | 필드 하단 4px | 보조 Text Secondary 또는 Error |

- 기본: Control Border 1px, Placeholder는 Text Secondary.
- 포커스: Accent 2px, 입력 내용은 그대로 유지.
- 오류: Error 2px + 기존 한글 안내 문구.
- 대표 커버 선택과 이름 입력 조건은 기존 PRD를 따른다. 커버 미선택 정책은 미결정이다.

### View Switch / Sort (S02) [미적용]

| 요소 | 크기·여백 | 스타일 |
|---|---|---|
| 전환 컨테이너 | 패딩 4px, 내부 간격 4px, 전체 높이 52px | Surface, Border 1px, radius 8px |
| 스택/그리드 옵션 | 최소 높이 44px, 좌우 12px, 아이콘 20px, 아이콘 간격 8px | Label, radius 4px |
| 정렬 표시 | 높이 44px, 아이콘 20px, 간격 4px | Text Secondary, Caption |

- 선택 옵션: Accent 배경 / On Accent 문구. 미선택: Surface / Text Secondary.
- 두 보기 방식은 동일한 S02 데이터와 화면 맥락을 유지한다.
- 정렬 옵션 및 보기 위치 보존 정책은 별도 결정 사항이며 새 기능을 정의하지 않는다.

### CD Stack / Selected Record (S02) [미적용]

| 요소 | 크기 및 여백 | 스타일 |
|---|---|---|
| 스택 탐색 영역 | 높이 400px, 가용폭 350px, 좌우 12px | BG, 필요 시 1px Border |
| 스택 아이템 | 가로 가용폭 326px, 이동 기준 간격 72px | 앨범 아트 면과 케이스 옆면 |
| CD 옆면 | 높이 26px | 커버 기반 색상, 가독성 확보 텍스트, radius 0px |
| 보이는 커버 면 | 최대 높이 56px | 원근감 있는 사다리꼴 표현 |
| 중앙 선택 CD | 기준 위치 중앙 | Accent 2px 테두리, 제목 강조 |
| 선택 정보 영역 | 위쪽 여백 16px, 패딩 상단 12px | Border 구분, 커버 64 × 64px, 텍스트 간격 4px |
| 위/아래 이동 | 44 × 44px, 아이콘 20px | 기존 Icon button, 버튼 간 4px |
| 상세 CTA | 높이 48px, 가용폭 | Primary, 선택 정보 하단 12px |

[확정] 위·아래 스크롤, 터치/마우스 드래그, 클릭, 위·아래 버튼 탐색을 지원한다.
[제안] 선택 이동은 260ms, 보기 전환 180ms의 짧은 전환을 사용하고, 현재 선택 CD에 정착하는 동작을 적용할 때는 사용자가 제어할 수 있도록 한다. 선택 강조가 나타나기 전에도 제목과 위치가 갱신되는 규칙의 상세 구현은 추후 검증한다. 지나친 회전·흔들림을 피하며 모션 감소 설정에서는 전환을 제거한다.

### Cover Picker (S03, S06) [미적용]

| 요소 | 크기 | 스타일 |
|---|---|---|
| 선택 커버 카드 | 기준 약 63.6 × 63.6px | 이미지 1:1, Case radius 3px |
| 그리드 | 5열, 8px 간격 | 정렬 유지, 콘텐츠 길이에 따라 행 추가 |
| 체크 표시 | 20 × 20px, 안쪽 4px | Accent, On Accent 체크 아이콘 16px |
| 선택 테두리 | 2px | Accent |

선택되지 않은 커버에는 체크 표시를 넣지 않는다. 선택 상태를 명확하게 구분한다.

### Track List / Track Edit Row (S04–S06) [미적용]

| 요소 | 크기·간격 | 스타일 |
|---|---|---|
| 음악 목록 행 | 최소 높이 64px, 상하 8px | 하단 Border 1px, BG |
| 곡 썸네일 | 44 × 44px | 앨범 아트 1:1, radius 3px |
| 텍스트 | 곡명 14px/20px, 아티스트 12px/18px | 사이 4px, 썸네일/텍스트 간 12px |
| 음악 추가/선택 버튼 | 44 × 44px, 아이콘 20px | Default는 Plus, Selected는 Accent + Check |
| 상세 곡 번호 | 12px/18px | Mono, Text Secondary |
| 편집 행 | 최소 높이 72px | 삭제·위/아래 이동 영역 확보 |
| 편집 썸네일 | 40 × 40px | CD case radius |
| 편집 조작 버튼 | 각각 44 × 44px, 간격 4px | 위/아래/삭제 규격 동일, 경계 위치 이동 비활성 |
| 편집 텍스트 | 곡명 14px/20px, 아티스트 12px/18px | 필요 시 줄바꿈, 조작 영역은 줄어들지 않음 |

- 선택 버튼과 편집 버튼은 같은 크기의 실제 조작 영역을 유지한다.
- S04 선택 곡 수는 하단 CTA 영역에서 표시한다.
- S06 첫 곡 위 이동, 끝 곡 아래 이동은 기존 비활성 상태 규칙을 따른다.

### Playlist Detail Header (S05) [미적용]

| 요소 | 크기·간격 | 스타일 |
|---|---|---|
| 대표 CD 케이스 | 120 × 120px | Case radius, 제한적인 Media Shadow |
| 정보와 커버 간격 | 16px | 옆으로 배치하고 정보는 가용폭 사용 |
| 플레이리스트 제목 | 24px/32px | Detail title, Text |
| 메타 정보 및 기록 | Caption 12px/18px, Body 16px/24px | Text Secondary / Text, 간격 8px |
| 편집 / 음악 추가 | 각 최소 높이 48px, 간격 12px | Secondary / Primary, 가로 균등 분할 |
| 수록곡 제목과 수 | 18px/26px, 12px/18px | Section / Caption |

### Bottom Action / Status & Empty State [미적용]

| 요소 | 크기·여백 | 스타일 |
|---|---|---|
| 하단 Action 영역(S04, S06) | 최소 높이 72px, 상하 12px, 좌우 20px | Surface, 상단 Border 1px |
| 곡 수 / CTA | 간격 12px, CTA 높이 48px | Caption 및 Primary, CTA는 가용폭 |
| 저장 완료 안내(S05) | 최소 높이 48px, 패딩 12px, 아이콘 20px | Selected BG, Success 체크, Text, radius 4px |
| 오류 안내(S03, S06) | 최소 높이 18px, 필드와 4px | Error, Caption, 필드와 연결 |
| 빈 결과(S04, S05) | 상하 48px, 좌우 16px, 아이콘 48px | 아이콘 Text Secondary, 문구 Body, 보조 Caption |
| 상태 아이콘/문구 간격 | 12px | 의미 있는 아이콘과 설명을 함께 표시 |

미결정 상태(최초 사용자 빈 상태, 검색/저장 실패, 편집 취소 확인 등)는 이전 UX Review에서 개선 후보로 제안되었다. 이 문서는 기존 상태를 위한 재사용 규격만 정의하며 해당 상태나 처리를 새로 확정하지 않는다.

## 11. 적용 범위 및 향후 검증

| 화면 | 컴포넌트 | 상태 |
|---|---|---|
| S01 홈 | AppBar, Brand, BottomNav, Buttons, Home Feature, Album Grid, Jewel Card | B안 최종 확정·정적 구현 |
| S02 내 컬렉션 | 공통 UI, S01 Jewel Card 재사용, View Switch, Sort, CD Stack, Selected Record | 확정 UX·시각 미적용 |
| S03 생성 | 공통 UI, Input, Textarea, Cover Picker, Error | 확정 UX·시각 미적용 |
| S04 음악 검색 및 추가 | 공통 UI, Search, Track List, Bottom Action, Empty | 확정 UX·시각 미적용 |
| S05 상세 | 공통 UI, Playlist Detail Header, Track List, Status, Empty | 확정 UX·시각 미적용 |
| S06 편집 | 공통 UI, Input, Textarea, Cover Picker, Track Edit Row, Bottom Action, Error | 확정 UX·시각 미적용 |

- UI 상태 처리는 기존 PRD에 정의된 선택, 유효성 검사, 검색 결과 없음, 수록곡 없음, 저장 완료 및 편집 상태를 유지한다. 최초 이용자 빈 상태, 오류 복구, 편집 취소 및 추가 음악 저장·복귀 방식 등 UX Review의 미결정 사항을 여기서 임의 확정하지 않는다.
- 실제 검색·저장·스택 조작과 모션은 미구현이다. S01 정적 HTML의 버튼 및 SVG는 해당 기능의 디자인 표현만 포함한다.
- 향후 화면을 구현할 때 6개 화면/15개 프레임 구조를 유지하고, B안의 재사용 컴포넌트를 우선한다.
- 현재 디자인을 유지하기 위해 index.html, style.css, wireframe.html 및 기존 기획 파일은 수정하지 않았다.
