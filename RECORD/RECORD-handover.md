# RE:CORD 프로젝트 인수인계
**Digital Record Archive · 최종 작업 상태 기준 2026-12-25**

이 문서는 다른 ChatGPT 계정에 RE:CORD 프로젝트를 넘겨 기존 기획·디자인·코드를 유지하며 작업하기 위한 인수인계본이다. 현재 확인 가능한 대화의 요구사항, 확정 내역, 실제 프로젝트 소스와 QA 문서를 기준으로 정리했다. 채팅의 모든 메시지를 그대로 내보낸 원본 대화록은 아니며, 확인할 수 없는 과거 어시스턴트 답변은 임의 복원하지 않았다.

## 0. 새 계정에서 먼저 할 일

1. 이 인수인계 문서와 같은 대화에 최신 `index.html`, `style.css`, `wireframe.html`, `PRD.md`, `reference.md`, `structure.md`, `design.md`를 첨부한다.
2. 파일 수정 전 기존 원본을 읽고 실제 구현 상태를 확인한다. 특히 최신 HTML/CSS가 정적 단계의 design.md보다 뒤에 업데이트되었다.
3. 아래 프롬프트를 복사해 새 계정의 첫 메시지로 사용한다.

> 너는 시니어 프로덕트 디자이너이자 UX/UI 디자이너, 프론트엔드 프로토타입 구현 파트너야. 첨부한 RECORD-handover.md와 프로젝트 파일을 읽고, RE:CORD의 최종 확정안 기준으로 이어서 작업해 줘. B안 Album Editorial, 블랙·네온 옐로우, CD 케이스 스택/그리드, 기존 S01~S06/15개 상태, 기존 정보 구조를 유지해. 이전 정적 단계에서 미구현이라고 표시된 기능이 최신 index.html에는 구현된 경우 실제 소스를 우선 확인해. 스택은 클릭·드래그·연속 세로 스크롤·관성·중앙 정착을 유지하고, 아래쪽 CD가 앞의 CD 위로 올라오지 않게 해. 음악 재생 등 PRD 외 기능을 임의로 추가하지 마. 수정할 때는 기존 index.html, style.css에 지정된 변경만 반영하고 다른 화면을 유지해. HTML 내부 CSS와 style.css를 동기화해. wireframe.html은 확정 Low-fi 원본이므로 수정하지 마. 미결정 사항은 결정된 것처럼 표현하지 말고, 실제 테스트와 정적 확인을 구분해. 코드 설명보다 실행 가능한 화면과 결과 파일을 우선 제공해.

### 파일의 역할 및 우선순위

| 파일 | 역할 | 확인 상태 |
|---|---|---|
| index.html | 최신 인터랙티브 프로토타입, 자체 CSS 및 JS, 15개 비교용 정적 상태 보존 | 최신 작업본 v10 |
| style.css | 최신 HTML과 일치하는 독립 CSS, 이미지 데이터 포함 | 최신 작업본 v9 |
| wireframe.html | 최종 확정 Low-fi 원본(6개 화면/15프레임) | v0; 변경 금지 |
| PRD.md | 원래 확정된 기획 범위와 요구사항 | v0 |
| reference.md | 확정 UX 패턴과 선정 이유 | v0 |
| structure.md | 화면 구성·정보 위계·상태 | v0 |
| design.md | S01 B안 확정 당시의 디자인 시스템 및 후속 화면 규칙 | v1; 시각 및 구현 상태 설명 일부는 역사적 |
| qa-result.md | 스택 대비 수정 당시 QA 기록 | 과거 정적 검증 보고서(이 문서 부록 E에 포함) |

- 제품 범위와 UX 구조의 기준: PRD, reference, structure, wireframe.
- 최종 화면 시각 표현과 현재 동작의 기준: 최신 index.html 및 style.css.
- 기존 디자인 토큰과 컴포넌트의 기준: design.md. 최신 코드와 다른 부분은 아래 변경 이력과 실제 CSS로 확인한다.
- 비교 보드의 15개 프레임은 디자인 검토용이며, 실제 서비스는 한 번에 하나의 화면을 보여준다.
- 비교 단계의 A/C 시안을 최종 시안으로 복구하거나 혼합하지 않는다.
- 파일을 수정하지 않고 필요한 경우 먼저 사용자에게 시안 또는 QA를 제시한다.

## 1. 프로젝트의 목적과 콘셉트

**음악을 듣는 공간이 아닌, 나만의 취향을 소장하는 공간.**

RE:CORD는 음반을 소장하는 아날로그 감성과 디지털 라이브러리의 편리함을 결합한 개인 음악 아카이브 서비스다. 단순 저장이 아니라 사용자의 취향과 기억을 플레이리스트라는 음반 컬렉션으로 수집하고 기록하며 다시 발견하도록 한다.

- Analog: LP와 CD의 물리적 형태 및 케이스 재질.
- Archive: 개인의 음악, 기록, 취향이 쌓이는 공간.
- Immersive: 입체적 음반 배치, 실제 음반장을 탐색하는 듯한 움직임.
- Minimal: 불필요한 장식 없이 핵심 정보와 조작에 집중.
- Album Editorial: 최종 B안. 음반 아트가 살아 있는 북릿, 반투명 디스크, 앨범 아트 배경과 LP 오브제.

핵심 경험은 저장한 플레이리스트의 감성적인 탐색과 효율적인 탐색을 사용자가 직접 선택하는 것이다. 일반 음악 스트리밍 서비스의 화면을 그대로 복제하지 않고 독자적인 음반 아카이브 UI를 유지한다. 음악을 실제로 재생하는 기능은 MVP에 포함하지 않는다.

## 2. 확정 서비스 구조·MVP 사용자 흐름

| ID | 화면 | 핵심 행동 | 다음 화면 |
|---|---|---|---|
| S01 | 홈 | 최근 컬렉션 열기, 전체 보기, 새 플레이리스트 | S05, S02, S03 |
| S02 | 내 컬렉션 | 스택 또는 그리드로 탐색, 플레이리스트 선택 | S05 |
| S03 | 플레이리스트 생성 | 이름 입력(필수), 기록(선택), 커버 선택, 음악 고르기 | S04 |
| S04 | 음악 검색 및 추가 | 곡명/아티스트 검색, 다중 선택, 저장/추가 | S05 또는 S06 |
| S05 | 플레이리스트 상세 | 정보·기록·수록곡 확인, 편집, 음악 추가 | S06, S04 |
| S06 | 플레이리스트 편집 | 정보 수정, 커버 변경, 음악 추가, 순서 변경, 삭제, 저장 | S05 |

- 생성: S01/S02 → S03 → S04 → S05(저장 완료).
- 탐색: S01 → S02(스택 ↔ 그리드) → S05.
- 편집: S05 → S06 → S05.
- 현재 프로토타입의 추가 음악 연결: S05 → S04 → S05 / S06 → S04 → S06 → S05.
- 이름이 비어 있거나 공백뿐이면 진행/저장 불가. 생성 시 0곡 선택이면 저장 불가.
- 곡 추가/선택 해제와 선택 곡 수 실시간 갱신, 검색 결과 없음, 상세 수록곡 없음, 저장 완료, 첫·마지막 곡 이동 제한을 지원하도록 설계했다.

### 확정 15개 프레임

| 프레임 ID | 상태 |
|---|---|
| S01 | 홈 기본 · B안 Album Editorial |
| S02-01 | CD 스택 기본 |
| S02-02 | CD 스택 다른 음반 선택 |
| S02-03 | CD 그리드 기본 |
| S03-01 | 플레이리스트 생성, 이름 입력 완료 |
| S03-02 | 플레이리스트 생성, 이름 미입력 |
| S04-01 | 음악 검색·추가, 0곡 선택 |
| S04-02 | 음악 검색·추가, 2곡 선택 |
| S04-03 | 음악 검색·추가, 검색 결과 없음 |
| S05-01 | 플레이리스트 상세 기본 |
| S05-02 | 플레이리스트 상세, 저장 완료 |
| S05-03 | 플레이리스트 상세, 수록곡 없음 |
| S06-01 | 플레이리스트 편집 기본 |
| S06-02 | 플레이리스트 편집, 곡 순서 변경 |
| S06-03 | 플레이리스트 편집, 이름 미입력 |

이들은 15개의 독립 제품 페이지가 아니다. 총 6개 화면의 기본·선택·예외·완료 상태 15개이다. 모든 상태 검토 모드에서는 독립 모바일 프레임으로 배치하고 상단에 ID와 화면명을 표시한다.

## 3. 최종 확정 디자인 방향

### 공통
- 모바일 기준 390×900px, 좌우 본문 여백 20px.
- 검정 기반, 네온 옐로우 포인트는 브랜드, 주요 버튼, 선택 상태에 제한.
- 사진 및 앨범 아트를 중심으로 표현. 일반 UI에는 과도한 입체감이나 발광 효과를 추가하지 않는다.
- 동일한 버튼, 입력, 목록, 상태 및 아이콘은 재사용 가능한 형태로 관리한다.
- 타이포그래피는 산세리프 중심, 모노스페이스는 번호·메타데이터 보조용.
- 일반 이름·곡 수는 이미지와 분리하여 읽기 쉽게 유지한다.
- 기본 색상은 HEX, 크기·여백은 px, 반복되는 값은 CSS 변수로 관리한다.
- 사용자가 지정한 부분만 수정한다. 전체 리디자인으로 확대하지 않는다.

### 핵심 토큰
| 역할 | 값 |
|---|---|
| Background | #090909 |
| Surface | #151515 |
| Surface Raised | #202020 |
| Border | #303030 |
| Control Border | #666666 |
| Text | #F6F6F2 |
| Secondary Text | #A0A0A0 |
| Accent / On Accent | #E5FF39 / #090909 |
| Error | #FF8A8A |
| Disabled BG / Text | #292929 / #828282 |
| 브랜드 | 20px/24px/800, 디스크 20px |
| 홈 Display | 32px/40px/800 |
| Page title | 28px/36px/700 |
| Section | 18px/26px/700 |
| Detail | 24px/32px/700 |
| Body | 16px/24px/400 |
| Label | 14px/20px/600 |
| Caption | 12px/18px/400 |
| Button | 14px/20px/700 |
| Spacing | 0,4,8,12,16,20,24,32,40,48px |
| Border | 1px, 선택·포커스 2px |
| Radius | 케이스 3px, 작은 영역 4px, 버튼 8px, 주요 카드 12px, 원형 999px |
| App bar / Bottom nav | 64px / 72px |
| 최소 조작 영역 | 44px; 주요 버튼 높이 48px 이상 |
| CD Grid | 3열, 열간 12px, 행간 24px |
| CD Stack | 높이 400px, 스텝 72px, 옆면 26px, 표면 56px |
| 선택 CD 미리보기 | 64px |
| 곡 목록 썸네일 / 행 | 44px / 최소 64px |
| 편집 썸네일 / 행 | 40px / 최소 72px |
| 상세 커버 | 120×120px |

글꼴: Pretendard, Inter, Noto Sans KR, Arial, sans-serif(웹폰트 외부 로드 없음). 정확한 변수 선언과 컴포넌트 세부 규격은 design.md 및 최신 style.css 참고. 위 표는 인수인계용 요약이며 새 디자인 값 제안이 아니다.

### S01 홈 — 최종 B안(Album Editorial)
앱바 → ‘나의 음악 기록’과 부제 → 최근 저장한 컬렉션 카드 → 최근 플레이리스트 3열 → 새 플레이리스트 → 하단 내비게이션.

- 최근 컬렉션: 앨범 아트 배경, LP 오브제와 정사각 커버가 겹쳐지는 구성. 176px 이미지 영역, 152px LP, 136px 슬리브, 카드 패딩 16px.
- 최근 플레이리스트: 투명 CD 주얼 케이스가 정면을 향하도록 3열. 북릿 아트 전체 표현, 반투명 디스크와 중심 홀, 케이스 힌지·반사광.
- 사용자가 지정한 수정: 좌상단 로고 크기 축소(20px); 최근 제목과 곡 수 사이 4px, 제목 높이를 불필요하게 두 줄로 고정하지 않음.
- 주요 CTA: 컬렉션 열기 네온 옐로우, 새 플레이리스트 아웃라인, 중앙 추가 버튼 네온 옐로우.
- 최종 확정 이후 홈의 정보 구조와 B안 시각 정체성은 유지.

### S02 내 컬렉션 — 가장 중요한 차별점
- 스택/그리드 전환은 동일한 저장 데이터에 대한 두 개 보기 방식이다.
- 스택: CD 케이스 옆면 및 커버 표면을 원근감 있게 세로로 배열한다. 스택을 움직이며 중앙 CD를 선택하고 하단에서 이름·곡 수·위치·커버 정보를 확인한 후 상세로 들어간다.
- 투명 플라스틱/글래스 느낌 케이스 처리, 테두리와 반사광을 추가해 실제 CD 케이스 안에 커버가 들어 있는 것처럼 표현한다.
- 레이어링: 아래쪽 케이스가 그 앞의 케이스 위로 올라오지 않도록 한다. 기존 사용자 수정 요구의 핵심은 가장 아랫부분 케이스가 4번째 케이스 위를 가리지 않게 하는 것이었다.
- 그리드: 정면 CD 케이스 3열, 제목과 곡 수, 선택 시 상세.
- 정렬은 기존 최근 저장순 표시를 유지하며 다른 정렬 옵션은 미정.
- 일반 UI에는 그림자/광택을 남용하지 않고 음반 오브제에만 제한.

### S03–S06
공통 B안의 색, 컴포넌트 및 간격을 적용한 후속 화면이다.
- S03: 이름, 기록, 대표 커버, 음악 고르기. 필수값 오류 및 비활성.
- S04: 검색창과 곡 리스트, 추가/선택 체크, 하단 개수와 CTA, 검색 없음.
- S05: 대표 케이스와 정보의 위계, 편집/음악 추가, 수록곡 목록, 저장 완료/빈 상태.
- S06: 입력값 및 대표 커버 수정, 추가 및 곡 위·아래 이동/삭제, 하단 저장. 첫/끝 이동 제어와 이름 오류.
- 과거 design.md의 [미적용] 표현은 정적 B안 확정 당시 기준이다. 현재 화면의 실제 CSS를 확인해 적용 상태를 판단한다.

## 4. 콘텐츠 및 이미지 레퍼런스

사용자가 제공한 스포티파이 플레이리스트 캡처와 앨범 이미지로 기존 예시를 교체했다. 스포티파이 UI를 모작하지 않고 RE:CORD의 CD 오브제에 적용한 참고 자료다. 이전에는 썸네일 확대 시 깨지는 문제를 지적해 더 큰 제공 이미지 중심으로 조정했다. 최신 CSS에는 이미지 데이터가 내장돼 있어 별도 원격 이미지 다운로드 없이 표시된다. 이미지 해상도는 사용자가 제공한 원본의 품질에 제한되며 실제 렌더링으로 확인해야 한다.

| 현재 예시 컬렉션 | 초기 곡 수 | 설명 |
|---|---:|---|
| Song of Songs | 212 | 사용자 제공 캡처 기준, 실제 확인 가능한 19곡만 로컬 목록에 포함 |
| ee-3 | 138 | 사용자 제공 캡처 기준, 확인 가능한 23곡만 로컬 목록에 포함 |
| Red Wine | 3 | 프로토타입용 예시 묶음 |
| 도모 | 6 | 프로토타입용 예시 묶음 |
| Professional | 4 | 프로토타입용 예시 묶음 |
| Milky | 4 | 프로토타입용 예시 묶음 |
| 비행 | 3 | 프로토타입용 예시 묶음 |
| Ask Courtney | 4 | 프로토타입용 예시 묶음 |
| The Box | 3 | 프로토타입용 예시 묶음 |

위 개수는 실제 Spotify 동기화 결과가 아니다. Song of Songs와 ee-3의 미제공 수록곡은 개수만 보존하고, 보이지 않는 곡 목록과 음악 파일은 만들어내지 않는다. 나머지 컬렉션과 구성 곡은 사용성 시연용이다. 커버/트랙 아트는 사용자가 올린 참고에서 가져온 자료이며, 공개 배포나 상용 서비스에서의 권리 확인은 별도 과제다. 새 계정에서는 소스에 이미 포함된 레퍼런스 이미지를 우선 재사용한다.

참고로 사용자가 제공한 이미지/곡명: 이수린 ‘새천년’, HEEDAE·CJAMM·블랙넛 ‘도모’, Nochang ‘CHING CHANG CHONG’, 이센스 ‘비행’, ‘Writer’s Block’, ‘What The Hell’, Offset ‘Professional’, Ty Dolla $ign·Chlöe ‘WIT IT’, Rsieh Raxan ‘so damn bad’, nate sib ‘hold on’, Roddy Ricch ‘The Box’, bKIDD ‘Milky’, Flatbush Zombies ‘Ask Courtney’, Sky Rey·Rocky ‘Class Clown’ 등. 음악 레퍼런스는 메타데이터와 이미지로만 사용한다.

## 5. 현재 실제 구현과 실행 방법

최신 index.html은 HTML/CSS만으로 만든 초기 정적 결과에서 JavaScript를 추가한 **클라이언트 측 인터랙티브 프로토타입**까지 발전했다. 디자인이 확정된 B안을 재사용했다.

- 파일을 브라우저에서 열면 실제 홈(S01)부터 시작한다.
- 주소 끝에 `?review=1`을 붙이면 스크립트의 실제 앱 전환을 건너뛰고 원래 15개 정적 디자인 프레임 비교 보드를 확인할 수 있다. 파일 미리보기에서 쿼리 또는 JS를 지원하지 않는 경우 로컬 Chrome에서 열어 확인한다.
- HTML은 style.css와 일치하는 CSS를 자체 포함하고, CSS에 이미지 데이터 URL이 포함돼 있다. 별도 CSS를 함께 보관하면 이어서 편집하기 좋다.
- 현재 데이터: 42개 로컬 곡 메타데이터, 9개 초기 컬렉션. 별도 서버, Spotify API, 오디오, 실시간 계정 연동 없음.
- 저장 키: localStorage의 `record.archive.local.v1`. 같은 브라우저/동일 실행 환경에서 유지된다. 브라우저 저장 데이터는 다른 계정으로 소스 파일만 옮겨도 자동 이전되지 않는다.
- 저장 실패가 발생해도 현재 구현은 실제 오류 복구 메시지를 제공하지 않는다. 로컬 저장 가능 여부를 실제 환경에서 확인할 것.
- 이름·메모·커버 입력, 검색(곡명/아티스트), 여러 곡 선택/해제, 생성과 저장, 상세 화면, 편집/순서 변경/삭제/곡 추가, 탭·뒤로·CTA 전환을 프로토타입으로 연결했다.
- 입력 필수값, 곡 수, 빈 검색 결과, 빈 상세 상태, 완료 배너, 첫/끝 곡 이동 비활성 상태를 표시한다.
- 디자인 검토용 `comparison-board`의 `concept` 프레임을 복제해 실제 앱 `record-live`에 표시한다. 별도 15개 실화면을 만들 필요가 없다.
- 코드 주요 함수: `renderHome`, `renderCollection`, `setupStack`, `renderForm`, `renderPicker`, `renderDetail`, `commitNew`, `searchTracks`, `appendUnique`, `move`, `persist`.
- 현 프로토타입에서는 커버의 초기값 night, 이미 포함된 곡 제외 및 중복 방지, 상세에서 즉시 추가 저장, 편집 중 추가 시 초안 반영 후 별도 저장, 상단 검색의 기존 곡 선택 화면 연결을 채택했다. 이는 기술 구현상 선택이며 제품 정책으로 새롭게 확정됐다고 보지 않는다.

## 6. 마지막 확정 수정 — 부드러운 스택 인터랙션

사용자의 마지막 피드백: “스택 부분이 스크롤 할때 너무 딱딱 되는거 같아 좀 스무스하게 스크롤 되었으면 좋겠음.”

이전에 스크롤 입력마다 정수 인덱스를 바꾸고 케이스 DOM을 새로 만들어 한 장씩 끊기는 듯한 움직임이 있었음. 최신 버전에서는 `setupStack()`과 스택 한정 CSS를 변경해 다음을 구현했다.

| 항목 | 최신 코드의 동작 |
|---|---|
| 연속 이동 | 케이스 DOM을 한 번만 생성하고 소수점 단위 위치를 translate3d로 이동 |
| 마우스/트랙패드 | wheel delta를 누적한 연속 목표값, 72px 기본 스텝, 배율 0.82 |
| 드래그 | 5px 이상 이동을 드래그로 판단, 손/포인터 이동량을 직접 반영 |
| 관성 | 릴리즈 시 속도 기반 이동, 최대 약 1.45칸 추가 이동 |
| 감속 | requestAnimationFrame 기반 지수 보간, 입력 중 48ms·정착 중 86ms 시간상수 |
| 정착 | 휠 입력 중단 후 160ms에 가장 가까운 정수 인덱스로 스냅, 부드럽게 중앙 정착 |
| 클릭 및 키보드 | CD 클릭, 위/아래 버튼, ArrowUp/ArrowDown으로 중앙 이동 |
| 케이스 표면 | 위치 및 clip-path/높이 전환 160ms ease-out |
| 레이어 | 중앙 가까운 CD를 높은 z-index로, 멀어질수록 낮게 배치 |
| 선택 정보 | 중앙에 가까운 케이스가 변경될 때 하단 정보 및 aria-pressed/current 갱신 |
| 접근성 | prefers-reduced-motion 반영, 키보드 탐색 및 포커스 관리 |

현재 스택 CSS는 `.record-live .stackarea.smooth-stack` 범위로 제한. 고정된 비교용 와이어·정적 프레임에 적용되지 않는다. 최초 위치, 실제 step 및 center는 영역 치수로 계산한다. CSS 내 과거 --motion-stack 값과 실제 JS/스택 전환 수치는 구별한다.

마지막 테스트는 Node 문법 및 모의 DOM/RAF 동작 테스트로 진행했다. 연속 위치, 스냅, 드래그/관성, 경계, 클릭, 키보드, 상세 연결, DOM 유지 등을 통과했다. **실제 브라우저에서 시각적 스크롤 체감 및 터치 기기 재검증은 아직 완료되지 않았다.**

## 7. 진행 이력 — 이전 요청과 최종 반영사항

1. 초기 컨셉: Digital Record Archive. 음반의 물리적 형태와 디지털 아카이빙의 편리함 결합.
2. 초기 UI가 Low-fi 같고 완성도가 낮아 보인다는 피드백. 블랙, 네온 옐로우, CD 케이스 스택 및 CD 그리드 두 보기 확정.
3. 스택의 클릭뿐 아니라 직접 잡고 위아래로 움직이는 드래그 탐색을 요청.
4. 디자인 방향성 문서화: 콘셉트/키워드/시스템/화면별 적용/원칙/최종 방향.
5. 모바일 Low-fi 요청: 흑백/회색, 기본 도형, X 플레이스홀더, 한국어 UX Writing, 장식 제외, 상태별 프레임. 중간 프롬프트의 ‘메뉴 찾기/조리 시간’은 다른 과제용 예시였으며 RE:CORD 기획·파일 내용은 S01 홈부터의 음악 아카이브로 확정.
6. 확정 와이어프레임 저장: menu-project 폴더, PRD/reference/structure/wireframe. 별도 버전별 파일과 중간 시안은 제외.
7. MVP User Flow 및 상태/예외 정리, 나머지 화면 Low-fi 제작, UX 검토(화면 수정 전 QA).
8. 확정 디자인 방향 기반 design.md 생성(토큰, 컴포넌트 규격). 기존 정보 구조·기능 유지.
9. S01에 A/B/C 3개 HTML/CSS 시안 제작. 초기 CSS 미적용처럼 보이는 화면 피드백.
10. 로고 축소 및 최근 플레이리스트 제목과 곡 수 간격 축소.
11. B안 Album Editorial 최종 선택. 실제 구현을 분석하여 design.md 업데이트, 화면 디자인 유지.
12. 나머지 S02~S06 및 상태에 B안 규칙 확장. 이 단계까지 기능 구현 제외라는 제한이 있었기 때문에 스택은 정적이었다.
13. 사용자 Spotify 레퍼런스 반영 요청. Song of Songs, ee-3, 힙합/R&B/인디 등 곡명·앨범 아트 반영. 깨짐 최소화를 위해 더 큰 제공 이미지 사용, CD 케이스 투명 재질 강화.
14. S02 최하단 케이스가 이전 케이스 위에 겹치는 문제 수정. 레이어 순서 유지.
15. 전체 UI QA 요청. 수정은 우선순위 1(규칙 위반) → 2(가독성) → 3(시각 개선) 순으로 하나만 선택하기로 함.
16. QA 1개만 수정: S02 작은 옆면 텍스트 대비. ee-3 배경 어둡게, Red Wine/Professional에 어두운 글자. 단색 기준 4.5:1 이상. 다른 정보 구조와 나머지 디자인 유지. 15개 프레임 정적 확인, 실제 렌더링은 미완료.
17. 인터랙션 연결 요청: 기존 HTML/CSS에 JS 추가, 정적 비교 보드 보존, 홈부터 생성/검색/상세/편집 흐름과 컬렉션 전환 구현. 음악 재생은 추가하지 않음.
18. 최종 스크롤 피드백: ‘너무 딱딱’ → 연속 위치·관성·감속·스냅 정착으로 변경. 디자인과 다른 화면은 유지. 최신 index.html v10, style.css v9.

## 8. QA 및 다음 작업

### 유지해야 하는 검증 기준
- design.md 및 확정 B안 준수 여부.
- 화면 간 시각적 일관성, 같은 컴포넌트 재사용 여부.
- 정보 위계, 가독성, 대비, 정렬 및 간격 일관성.
- 확정 와이어프레임 대비 정보/상태 누락 및 신규 기능 추가 여부.
- 핵심 사용자 목적 달성, CTA 명확성, 불필요한 단계, 피드백 및 복구 가능성.
- 수정할 때는 QA에서 문제점/발생 이유/개선안/우선순위를 표로 제시하고, 요청 전 화면을 변경하지 않는다.
- 사용자가 하나만 수정하라고 하면 규칙 위반 → 가독성 → 시각 개선 순서로 하나만 선택한다. 수정 뒤 나머지 화면도 확인한다.
- 요청 시 수정화면 미리보기, 전체 화면 검증 결과, 결과 파일 세 가지 제공.
- 테스트 수행 범위 및 미검증 항목을 사실대로 명시한다.

### 미확정 및 후속 검증
- 실제 모바일/브라우저에서 스택을 천천히 스크롤·빠르게 스크롤·드래그해 관성과 중앙 정착의 체감, 케이스 겹침, 페이지 스크롤 충돌을 확인.
- 마우스, 트랙패드, 모바일 터치, 키보드, 모션 감소 환경을 비교.
- 전체 15개 디자인 프레임과 6개 실제 화면을 육안 검증. QA 대비는 기존 단색 계산이며 밝은 반사광 위의 실제 대비 검증 필요.
- 실제 Spotify 등 음악 데이터 제공처, 권한/연동 방식, 서버 저장·인증, 데이터 동기화는 미정. 새 계정에서 개인 Spotify에 자동 접속했다고 주장하지 않는다.
- 커버 미선택 처리, 추가 정렬 옵션, 보기 방식 영구 저장, 중복곡 제품 정책, 추가 저장/복귀의 제품 정책, 편집 취소 확인은 미정(현 프로토타입 선택과 분리).
- 저장 실패, 검색 실패/지연, 최초 사용자의 빈 전체 컬렉션 등 추가 예외는 후보이며 확정 MVP 기능으로 임의 확대하지 않음.
- design.md에 남은 B안 초기 예시 앨범명, 미적용 표시, 이미지 시트, 정적 구현 상태는 후속 실제 코드와 다르므로 필요 시 사용자의 승인하에 문서를 최신 상태로 갱신한다.
- 특정 레퍼런스나 미제공 곡의 데이터·이미지·음악을 새로 추정해 생성하지 않는다.
- 새 계정에서 기존 HTML/CSS와 원본 와이어프레임을 먼저 열어 비교하고, 요청 받은 변경만 진행한다.

---

# 원본 기획 문서 부록
아래는 기존 파일을 원문 그대로 덧붙인 참고용이다. 과거 문서가 설명하는 시점과 현재 구현의 차이는 본문에서 구분한다. 기존 파일은 별도로 보관하고 수정하지 않았다.


---

## 부록 A. PRD.md — 원문

# RE:CORD — 서비스 기획 및 요구사항 (PRD)

## 1. 서비스 개요

- 서비스명: RE:CORD
- 디자인 콘셉트: Digital Record Archive
- 서비스 정의: 음반을 소장하는 아날로그 감성과 디지털 라이브러리의 편리함을 결합한 개인 음악 아카이브.
- 핵심 가치: 음악을 단순히 저장하는 것이 아니라, 사용자가 취향과 기억을 플레이리스트로 수집·기록하고 다시 발견할 수 있도록 한다.

## 2. 핵심 사용자 시나리오

- 사용자는 홈에서 최근 저장한 플레이리스트를 확인하거나 새 플레이리스트를 만든다.
- 사용자는 저장한 플레이리스트를 CD 스택 또는 CD 그리드 방식으로 탐색하고 상세 정보를 확인한다.
- 사용자는 이름, 기록, 대표 커버를 설정하고 음악을 검색·선택하여 플레이리스트를 저장한다.
- 사용자는 기존 플레이리스트의 정보와 수록곡을 편집하고 저장한다.

## 3. MVP 기능 요구사항

| ID | 기능 | 확정된 요구사항 |
|---|---|---|
| S01 | 홈 | 최근 저장한 컬렉션, 최근 플레이리스트, 전체 컬렉션 및 새 플레이리스트 생성 진입을 제공한다. |
| S02 | 내 컬렉션 | 저장된 플레이리스트를 CD 스택과 CD 그리드 두 가지 방식으로 탐색한다. 스택은 클릭, 세로 스크롤, 드래그 및 위·아래 이동을 지원하며 선택한 플레이리스트의 상세 화면으로 이동한다. 그리드에서도 원하는 플레이리스트의 상세 화면으로 이동한다. |
| S03 | 플레이리스트 생성 | 플레이리스트 이름(필수), 기록(선택), 대표 커버 선택 영역을 제공한다. 이름을 입력해야 음악 선택 단계로 이동할 수 있다. |
| S04 | 음악 검색 및 추가 | 곡명 또는 아티스트 검색, 여러 곡 선택 및 해제, 선택 곡 수 표시, 플레이리스트 저장을 제공한다. 생성 흐름에서 선택 곡이 0개이면 저장할 수 없으며 검색 결과가 없으면 안내를 표시한다. |
| S05 | 플레이리스트 상세 | 대표 커버, 이름, 곡 수, 날짜, 개인 기록 및 수록곡을 표시한다. 편집 및 음악 추가로 진입할 수 있다. 저장 완료와 수록곡 없음 상태를 제공한다. |
| S06 | 플레이리스트 편집 | 이름, 기록, 대표 커버와 수록곡을 편집한다. 음악 추가, 곡 순서 변경, 곡 삭제를 제공한다. 저장하기를 눌렀을 때 변경을 반영하며 이름 미입력 시 저장할 수 없다. |

## 4. 핵심 사용자 흐름

- 생성: S01 또는 S02 → S03 → S04 → S05
- 탐색: S01 → S02 → S05
- 편집: S05 → S06 → S05

## 5. 디자인 및 범위

- 모바일 기준 독립 화면 390 × 900px, 핵심 화면 6개, 상태별 총 15개 프레임으로 확정한다.
- Low-fi 단계에서는 화이트·그레이·블랙, 기본 도형·선·텍스트 및 X 이미지 플레이스홀더를 사용한다.
- 상위 디자인 방향은 블랙 기반과 네온 옐로우 계열 포인트, 실제 CD의 물리적 형태를 살린 시각 경험이다. Low-fi에는 해당 색상과 장식을 적용하지 않는다.
- 음악 재생 등 기존 MVP에 포함되지 않은 기능은 추가하지 않는다.
- 와이어프레임의 플레이리스트명, 곡명, 날짜 및 곡 수는 구조 확인용 예시이며 서비스 요구 데이터로 고정하지 않는다.

## 6. 미결정 사항

- 음악 검색 데이터 제공처, 실제 저장 방식 및 기술 구현.
- 대표 커버 미선택 시 기본값 처리 방식.
- 최근 저장순 이외의 정렬 옵션 및 보기 방식 유지 여부.
- 기존 플레이리스트에 곡을 추가할 때의 상세 저장·복귀 규칙, 기존 중복곡 처리.
- 네온 옐로우의 최종 컬러 토큰과 상세 모션 수치.
- 현재 확정된 와이어프레임에 없는 새로운 상태 및 기능은 정의하지 않는다.

## 7. 기준 산출물

- wireframe.html: 최종 확정한 Low-fi 와이어프레임 원본.
- reference.md: 확정한 UX 패턴과 선정 이유.
- structure.md: 화면별 정보 위계, 동작 및 상태.



---

## 부록 B. reference.md — 원문

# RE:CORD — 확정 UX 패턴과 선정 이유

## 1. 디자인 콘셉트

Digital Record Archive: 음반의 물리적 소장 경험을 디지털 라이브러리에 적용한다. 아날로그 감성을 유지하되 정보를 탐색하고 조작하는 과정은 직관적이고 간결하게 구성한다.

| 핵심 키워드 | 디자인 방향 |
|---|---|
| Analog | LP와 CD의 형태를 활용해 음반을 소장하는 감성을 표현한다. |
| Archive | 개인의 음악과 기억이 쌓이는 컬렉션 공간을 구성한다. |
| Immersive | 음반의 원근감과 입체적인 배치를 통해 탐색 경험을 강조한다. |
| Minimal | 장식을 최소화하고 음악 콘텐츠와 핵심 기능에 집중한다. |

## 2. 확정 UX 패턴

| 패턴 | 적용 화면 | 선정 이유 |
|---|---|---|
| 최근 컬렉션 중심 홈 | S01 | 최근 기록에 쉽게 접근하고 수집한 음악이 서비스의 중심임을 전달한다. |
| CD 스택 뷰 | S02 | CD 케이스의 옆면과 입체적인 배치를 통해 음반장을 직접 탐색하는 소장 경험을 표현한다. |
| 세로 스크롤·드래그·클릭 | S02 | CD를 잡고 넘기는 탐색 감성을 제공하면서 일반적인 선택 방식도 지원한다. |
| 선택 CD 정보 및 상세 진입 | S02 | 현재 선택된 플레이리스트명과 곡 수를 명확히 전달하고 상세 진입을 쉽게 한다. 위·아래 이동 버튼도 제공한다. |
| CD 그리드 뷰 | S02 | CD를 3열로 펼쳐 보여 주어 여러 컬렉션을 빠르게 비교하고 원하는 플레이리스트를 찾을 수 있도록 한다. |
| 스택/그리드 전환 | S02 | 동일한 저장 컬렉션을 감성적인 탐색 방식과 효율적인 탐색 방식 중 선택해 볼 수 있도록 한다. |
| 상단 탐색 요소 및 하단 내비게이션 | S01–S06 | 확정 와이어프레임에서 홈, 생성, 컬렉션 등 주요 진입점을 일관되게 배치한다. |
| 정보 입력 후 곡 선택 | S03–S04 | 플레이리스트 기본 정보 설정과 음악 선택을 분리하여 한 단계의 입력 부담을 낮춘다. |
| 곡 목록과 다중 선택 | S04 | 곡명과 아티스트, 선택 여부를 명확하게 구분하고 선택 곡 수와 저장 행동을 연결한다. |
| 대표 커버·기록·수록곡의 구분 | S05 | 플레이리스트의 정체성과 개인 기록을 먼저 보여 주고 세부 곡 정보로 이어지도록 한다. |
| 인라인 편집 및 저장 | S06 | 정보 수정과 곡 순서 변경·삭제를 명확한 조작 영역으로 제공하고 저장 행동을 구분한다. |
| 필수값·선택 상태·예외 안내 | S03–S06 | 진행 가능 여부와 현재 상태를 전달하여 입력 및 탐색 과정의 혼란을 줄인다. |

## 3. 디자인 시스템 방향

- 블랙 기반의 정돈된 인터페이스와 네온 옐로우 계열의 제한적인 포인트 사용을 상위 시각 방향으로 한다.
- 앨범 아트와 실제 CD 케이스 형태를 핵심 시각 요소로 사용하며 일반 UI의 불필요한 입체 효과를 줄인다.
- 가독성 높은 산세리프, 규칙적인 여백과 정렬, 일관된 버튼·입력 요소·목록을 지향한다.
- 음반과 CD 케이스는 각진 형태, 버튼과 입력 요소에는 작은 Radius를 사용한다.
- 스택 탐색과 보기 전환 등은 깔끔하고 부드러운 인터랙션을 지향한다.
- 확정 Low-fi는 색상·이미지·장식 효과 대신 회색조와 기본 형태, X 플레이스홀더만으로 구조와 사용성을 검토한다.

## 4. 미결정 사항

- 정확한 컬러 HEX 값, 타이포그래피 토큰, 여백 토큰 및 모션 수치.
- 기본 보기 선택의 영구 저장 여부.
- 세부 정렬 옵션.
- 확정 원본에 표현되지 않은 별도 UX 패턴은 선정하지 않는다.



---

## 부록 C. structure.md — 원문

# RE:CORD — 화면 구성·정보 위계·동작 및 상태

## 1. 공통 화면 구조

- 모바일 390 × 900px 독립 프레임.
- 상단: RE:CORD 로고, 검색 및 추가 아이콘.
- 중앙: 화면별 핵심 콘텐츠 및 화면 내 주요 행동.
- 하단: 홈 / 플레이리스트 생성 / 컬렉션 내비게이션.
- S04 및 S06의 하단에는 선택 또는 편집 상태와 주요 저장 CTA를 별도로 배치한다.
- 동일한 UI 구성요소는 일관된 형태와 간격으로 표시한다.

## 2. 화면별 정보 위계 및 동작

### S01 · 홈

1. 나의 음악 기록(화면 제목).
2. 최근 저장한 컬렉션: 음반 이미지, 플레이리스트명, 기록.
3. '컬렉션 열기' CTA.
4. 최근 플레이리스트 목록 및 '전체 보기'.
5. '새 플레이리스트' CTA.

동작: 최근 컬렉션 및 플레이리스트 상세 확인, 전체 컬렉션(S02) 탐색, 생성(S03) 진입.

### S02 · 내 컬렉션

1. 화면 제목, 플레이리스트 수.
2. 스택/그리드 전환, 최근 저장순 표시.
3. 현재 보기 방식에 따른 컬렉션 콘텐츠.

스택 뷰:
- CD 케이스 옆면을 세로 방향으로 쌓아 보여 준다.
- 클릭, 스크롤, 드래그 및 위·아래 버튼으로 탐색한다.
- 선택 CD의 상태와 하단 플레이리스트 정보(현재 위치, 전체 수, 곡 수, 이름, 커버)를 갱신한다.
- '플레이리스트 보기' CTA로 S05에 진입한다.

그리드 뷰:
- CD 케이스를 3열로 배치한다.
- 각 카드에 커버, 플레이리스트명, 곡 수를 표시한다.
- 원하는 카드를 선택하여 S05에 진입한다.

### S03 · 플레이리스트 생성

1. 뒤로 및 화면 제목.
2. 플레이리스트 이름(필수).
3. 기록(선택).
4. 대표 커버 선택 영역(선택된 커버 표시).
5. '음악 고르기' CTA.

동작: 기본 정보 입력 및 커버 선택 후 S04로 이동한다. 이름이 비어 있으면 필수 입력 안내를 표시하고 CTA를 비활성화한다.

### S04 · 음악 검색 및 추가

1. 뒤로 및 화면 제목.
2. 곡명 또는 아티스트 검색 입력 영역.
3. 검색 결과: 커버 플레이스홀더, 곡명, 아티스트, 추가/선택 표시.
4. 하단 선택 곡 수 및 '플레이리스트 저장' CTA.

동작: 곡을 검색하고 여러 곡을 선택하거나 해제한다. 선택 곡 수에 따라 저장 CTA의 활성 상태를 표시한다. 생성 흐름에서 저장 시 S05로 이동한다. 검색 결과가 없으면 안내 문구를 표시한다.

### S05 · 플레이리스트 상세

1. 내 컬렉션으로 돌아가기.
2. 대표 커버, 플레이리스트명, 곡 수, 날짜, 기록.
3. '편집', '음악 추가' CTA.
4. 수록곡 제목과 곡 수, 개별 곡의 커버·곡명·아티스트·순서.

동작: 편집(S06) 또는 음악 추가(S04)로 진입한다. 저장 완료 시 안내를 표시하고 수록곡이 없으면 빈 상태를 표시한다.

### S06 · 플레이리스트 편집

1. 취소 및 화면 제목.
2. 기존 플레이리스트 이름, 기록, 대표 커버 편집.
3. 수록곡 목록과 음악 추가 진입점.
4. 곡별 위·아래 이동, 삭제 조작.
5. 하단 곡 수 및 '저장하기' CTA.

동작: 정보를 수정하거나 곡 순서를 변경·삭제한다. 첫 곡의 위 이동 및 마지막 곡의 아래 이동은 비활성 상태로 표시한다. 이름이 비어 있으면 안내와 저장 비활성 상태를 표시한다. 저장하기를 눌렀을 때 변경사항을 반영하고 S05로 돌아간다.

## 3. 확정 프레임 및 상태 목록

| 프레임 ID | 화면명 | 표시할 상태 |
|---|---|---|
| S01 | 홈 · 기본 | 최근 컬렉션, 최근 플레이리스트 및 생성 CTA |
| S02-01 | 스택 · 기본 | 기본 선택 CD 및 정보, 상세 진입 CTA |
| S02-02 | 스택 · 다른 음반 선택 | 선택된 CD 및 하단 정보 변경 |
| S02-03 | 그리드 · 기본 | 그리드 선택 상태 및 CD 카드 목록 |
| S03-01 | 기본 · 이름 입력 완료 | 이름 입력 및 음악 고르기 CTA 활성 |
| S03-02 | 예외 · 이름 미입력 | 필수 입력 안내 및 CTA 비활성 |
| S04-01 | 기본 · 0곡 선택 | 곡 목록, 선택 수 0, 저장 CTA 비활성 |
| S04-02 | 선택 · 2곡 선택 | 선택 체크 표시, 선택 수 2, 저장 CTA 활성 |
| S04-03 | 예외 · 검색 결과 없음 | 검색 결과 없음 안내 및 저장 CTA 비활성 |
| S05-01 | 상세 · 기본 | 상세 정보 및 수록곡 |
| S05-02 | 상태 · 저장 완료 | 저장 완료 안내 및 상세 정보 |
| S05-03 | 예외 · 수록곡 없음 | 빈 수록곡 안내 및 음악 추가 CTA |
| S06-01 | 편집 · 기본 | 기존 정보 및 곡별 편집 조작, 저장 CTA 활성 |
| S06-02 | 편집 · 곡 순서 변경 | 변경된 수록곡 순서, 저장 CTA 활성 |
| S06-03 | 예외 · 이름 미입력 | 필수 입력 안내 및 저장 CTA 비활성 |

총 6개 핵심 화면, 15개 독립 프레임.

## 4. 사용자 흐름

- 생성: S01 / S02 → S03 → S04 → S05.
- 탐색: S01 → S02 → S05.
- 편집: S05 → S06 → S05.
- 컬렉션 보기 전환: S02 스택 ↔ S02 그리드.

## 5. 미결정 사항 및 산출물 범위

- 공통 상단 검색 아이콘의 세부 연결 대상.
- 기존 플레이리스트 음악 추가의 구체적인 저장 및 복귀 동작.
- 정렬 메뉴의 세부 옵션, 대표 커버 미선택 처리, 편집 취소 시 변경사항 확인 방식.
- 현재 원본은 정적 Low-fi 와이어프레임이다. 위 동작은 확정 설계 의도를 설명하며 HTML에서 실제 기능 실행을 보장하는 것은 아니다.
- 확정 원본에 없는 추가 화면과 상태는 포함하지 않는다.



---

## 부록 D. design.md — 원문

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



---

## 부록 E. qa-result.md — 원문

# RE:CORD — UI QA 전체 화면 검증 결과

검토 기준: 최신 index.html, style.css, design.md, wireframe.html.

## 1. 선정 및 수정 범위

- 선정한 항목 1개: S02 CD 스택의 제목·곡 수 텍스트 대비 개선.
- 기존 design.md의 일반 텍스트 대비 기준 4.5:1을 우선 적용.
- ee-3는 측면 배경을 소폭 어둡게 하고, Red Wine과 Professional은 어두운 텍스트를 적용.
- 이외 정보 구조, 이미지, 컴포넌트, 간격, 스택 레이어 및 화면 디자인은 변경하지 않음.

| 앨범 | 수정 전 대비 | 수정 후 대비 | 판정 |
|---|---:|---:|---|
| ee-3 | 4.33:1 | 5.47:1 | 단색 기준 충족 |
| Red Wine | 3.59:1 | 5.12:1 | 단색 기준 충족 |
| Professional | 3.67:1 | 5.01:1 | 단색 기준 충족 |

※ 단색 배경을 기준으로 계산한 수치이며, 반사광과 그라데이션의 최종 렌더링 대비는 별도 확인이 필요함.

## 2. 전체 15개 프레임 검증

수정 전·후 프레임 HTML 동일 여부는 이전 수정 작업의 비교 검증 결과이며, 이번 검토에서는 최신 파일의 각 프레임을 파싱하고 수정된 CSS가 적용되는 범위를 확인하였다.

| 화면 ID 및 상태 | 정적 검증 결과 | 비고 |
|---|---|---|
| S01 홈 기본 · Album Editorial | 기존 구조 유지 확인 | 수정 CSS 적용 대상 없음 |
| S02-01 내 컬렉션 스택 · 기본 | 대비 규칙 적용 확인 | 수정 대상 CD 옆면 3개 |
| S02-02 내 컬렉션 스택 · 다른 음반 선택 | 대비 규칙 적용 확인 | 수정 대상 CD 옆면 2개 |
| S02-03 내 컬렉션 그리드 · 기본 | 기존 구조 유지 확인 | 수정 CSS 적용 대상 없음 |
| S03-01 플레이리스트 생성 기본 · 이름 입력 완료 | 기존 구조 유지 확인 | 수정 CSS 적용 대상 없음 |
| S03-02 플레이리스트 생성 예외 · 이름 미입력 | 기존 구조 유지 확인 | 수정 CSS 적용 대상 없음 |
| S04-01 음악 검색 및 추가 기본 · 0곡 선택 | 기존 구조 유지 확인 | 수정 CSS 적용 대상 없음 |
| S04-02 음악 검색 및 추가 선택 · 2곡 선택 | 기존 구조 유지 확인 | 수정 CSS 적용 대상 없음 |
| S04-03 음악 검색 및 추가 예외 · 검색 결과 없음 | 기존 구조 유지 확인 | 수정 CSS 적용 대상 없음 |
| S05-01 플레이리스트 상세 상세 · 기본 | 기존 구조 유지 확인 | 수정 CSS 적용 대상 없음 |
| S05-02 플레이리스트 상세 상태 · 저장 완료 | 기존 구조 유지 확인 | 수정 CSS 적용 대상 없음 |
| S05-03 플레이리스트 상세 예외 · 수록곡 없음 | 기존 구조 유지 확인 | 수정 CSS 적용 대상 없음 |
| S06-01 플레이리스트 편집 편집 · 기본 | 기존 구조 유지 확인 | 수정 CSS 적용 대상 없음 |
| S06-02 플레이리스트 편집 편집 · 곡 순서 변경 | 기존 구조 유지 확인 | 수정 CSS 적용 대상 없음 |
| S06-03 플레이리스트 편집 예외 · 이름 미입력 | 기존 구조 유지 확인 | 수정 CSS 적용 대상 없음 |

## 3. 공통 검증

- 총 프레임: 15/15개 확인.
- 의도한 수정 대상: S02-01 및 S02-02의 5개 표시 위치.
- 최종 HTML 내부 스타일과 별도 CSS 일치 확인.
- 원본 wireframe.html의 해시가 이전 검증 결과와 동일함.
- 다른 QA 항목은 수정하지 않음.

## 4. 검증 한계

실제 브라우저에서 화면별 육안 확인 및 텍스트 렌더링 확인은 미완료. 로컬 렌더러가 실행되지 않았고, 클라우드 미리보기도 로그인 화면으로 연결되어 접근할 수 없었다. 따라서 검증 결과는 정적 코드 확인 및 단색 대비율 계산에 한정되며, 실제 디바이스에서 재검증해야 한다. 기능 구현은 기존 정적 HTML/CSS 범위에 포함되지 않는다.

