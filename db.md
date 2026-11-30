# DB 구조와 스튜디오·데모 데이터 분리

> 2026-11-26 기준(결정 CG-a: RLS 미사용). SQL: [0001_init.sql](supabase/migrations/0001_init.sql)(표·권한 회수), [0002_launches.sql](supabase/migrations/0002_launches.sql)(메뉴 2 칸 추가).
>
> | 마이그레이션 | 개발 DB(`goyo-studio-dev`) | 운영 DB(`goyo-studio-prod`) |
> |---|---|---|
> | 0001 | 적용(11-25) | 적용(11-26) |
> | 0002 | 적용(11-26) | 적용(11-26) |
>
> 적용은 운영자가 Supabase SQL Editor에서 직접 했고, 확인 SQL로 표 수·환경 꼬리표·운영자 등록·공개 역할 권한 회수를 확인했습니다.

## 1. 데이터를 두는 곳

| 데이터 | 스튜디오 | 데모 |
|---|---|---|
| 방문·이벤트 집계 | PostHog에서 서버가 조회(읽기 전용), 응답은 `api_cache`에 집계값만 | 저장소 안 가상 데이터(`src/demo/`) |
| 이벤트 정의(택소노미) | `events`, `event_properties`, `event_relations` | 정의 사본(`src/data/events-seed.json`) + 설계한 이벤트는 브라우저 localStorage |
| 기능 출시·분석·결정 | 기본 사례(라디오·일본어·세신실)는 코드(`src/lib/launch/studioCases.ts`, 정의만), 등록한 기능은 `features`, 결정은 `decisions`(`feature_events`·`analyses`는 아직 안 씀) | 가상 사례(`src/demo/launches.ts`) + 등록한 기능·결정은 localStorage |
| 캠페인·UTM·문구 | `campaigns`, `utm_links`, `content_drafts` | localStorage |
| AI 사용량 | `ai_calls`(토큰 수만, 프롬프트 본문 없음) | 서버 메모리 카운터 + OpenAI 데모 프로젝트 월 지출 상한 |

- 데모는 스튜디오 DB에 접속하지 않습니다(데모 배포에는 Supabase 환경변수 자체가 없음).
- 개별 이용자를 식별할 수 있는 정보, 기기 식별값, 키는 저장하지 않습니다.

## 2. 테이블

| 테이블 | 내용 | 주요 검사 조건 |
|---|---|---|
| `operators` | 운영자 명단(로그인 사용자 id) | 서버만 읽음, 화면에서 수정 불가 |
| `app_meta` | 환경 꼬리표(`env` = development / production) | 프로젝트마다 한 줄 |
| `events` | 이벤트·ui_click 대상 정의, 상태(설계/구현됨/검증됨/수집 종료), 정리 후보, AI 초안, 확정 시각, **검증일** | (종류, 이름, 구분) 중복 금지 |
| `event_properties` | 속성·타입·필수 여부·허용 값·예시 | 이벤트 안 이름 중복 금지 |
| `event_relations` | 중복·애매·파생·순서 관계 | 자기 자신과 관계 금지 |
| `features` | 기능, 출시 시각(예정이면 비움), 가설, 목표 KPI, 상태, 연결 이벤트 이름(`event_names`), 비교 방식(`group_dim`: PC vs 모바일 / 없음), 전후 비교 기간(`window_days`) | 상태 3가지. 0002에서 칸 추가 |
| `feature_events` | 기능 ↔ 이벤트 연결 | |
| `analyses` | 전후 기간, 비교군, 지표 정의, 운영자 제외 방식, 결과(집계값), 주의 사항, AI 요약·모델·프롬프트 버전 | 전 기간이 후 기간보다 앞서야 함 |
| `decisions` | 결정, 이유, 버린 안, 근거, 대상 기능(`launch_key`: 기본 사례 키 또는 등록한 기능 id) | 0002에서 칸 추가 |
| `campaigns` | 이름, 기간, utm_campaign | 종료일 ≥ 시작일 |
| `utm_links` | UTM 값, 완성 주소 | https 주소만, 같은 주소 중복 금지 |
| `content_drafts` | 원문, 언어, 플랫폼, 문구, 해시태그, 사실 확인, 상태, 버전 | '확인 완료'는 사실 확인 필수 |
| `ai_calls` | 용도, 모델, 토큰 수, 성공 여부 | |
| `api_cache` | PostHog 응답 캐시(집계값), 만료 시각 | |

## 3. 접근 방식: RLS 없이 서버 전용(결정 CG-a)

### 왜 RLS를 쓰지 않나
- RLS(행 단위 권한 정책)는 브라우저가 공개 키로 DB에 직접 붙을 때 "누가 어떤 행을 볼 수 있나"를 DB가 판단하게 하는 장치입니다.
- 이 도구는 사용자가 운영자 1명이고, **브라우저가 DB에 직접 붙는 경로를 아예 만들지 않았습니다.** 지킬 경로가 없으니 정책 대신 경로를 닫았습니다.
- 운영자가 RLS를 쓰지 않기로 결정했고(11-25, CG-a), 대신 아래 네 겹으로 막습니다.

| 겹 | 무엇을 막나 | 어디서 |
|---|---|---|
| 1. 서버 전용 접근 | DB 키가 브라우저로 나가는 것 | service role 키는 서버 환경변수에만, `src/lib/supabase/admin.ts`(`server-only`), `npm run check:bundle` |
| 2. 공개 역할 권한 회수 | 공개 키로 표를 읽고 쓰는 것 | `0001_init.sql`: `anon`·`authenticated`의 표·순번·함수 권한과 기본 권한 회수 |
| 3. `requireOperator()` | 로그인하지 않았거나 운영자가 아닌 요청 | 모든 데이터 함수 첫 줄(`src/lib/data/studio.ts`) + 모든 요청 입구(`src/proxy.ts`) |
| 4. 환경 꼬리표 검사 | 개발 앱이 운영 DB에 쓰는 것(또는 반대) | `GOYO_ENV`와 `app_meta.env`가 다르면 쓰기 차단·빨간 경고(`src/lib/envGuard.ts`) |

- 얻은 것과 포기한 것: 구조가 단순해진 대신 DB 안의 2차 방어선을 포기했습니다. 그래서 새 데이터 함수를 만들 때 `requireOperator()`를 빠뜨리지 않는 것이 가장 중요합니다.

### 자세히
- **RLS(행 단위 권한 정책)는 쓰지 않습니다.** 대신 DB는 **서버에서만** service role 키(`SUPABASE_SERVICE_ROLE_KEY`, 서버 전용)로 읽고 씁니다.
- 브라우저는 DB에 직접 닿지 않습니다. 브라우저용 Supabase 연결 코드가 없습니다.
- 공개 역할(`anon`: 로그인 전, `authenticated`: 로그인 후)의 **표·순번·함수 권한을 모두 회수**합니다. 앞으로 만들 표에도 자동으로 붙지 않게 기본 권한도 회수합니다. 그래서 공개 키(anon key)가 알려져도 이 표들은 API로 읽거나 쓸 수 없습니다.
  - 고른 이유: 가장 단순하고 확실합니다. 다른 방법(공개되지 않는 스키마에 표 두기)은 Supabase 서버 라이브러리가 공개된 스키마만 다룰 수 있어, 서버도 DB에 직접 연결(새 패키지·DB 비밀번호)해야 해서 더 복잡합니다.
- 로그인(Supabase Auth)은 그대로 씁니다. 공개 키는 로그인·세션 확인에만 쓰입니다.
- 운영자 확인: 서버가 service role로 `operators` 표를 읽어 지금 사용자가 있는지 봅니다.
- service role 키를 쓰는 코드(`src/lib/supabase/admin.ts`)에는 `server-only`가 붙어 있어 브라우저 코드에서 불러오면 빌드가 실패합니다. 빌드 결과물에 키가 섞이지 않았는지 `npm run check:bundle`로 검사합니다.

## 4. 서버 쪽 확인

1. `src/proxy.ts`: 스튜디오 모드에서 모든 요청 전에 로그인·운영자 여부를 확인하고, 아니면 `/login`으로 보냅니다.
2. `src/lib/auth.ts`의 `requireOperator()`: 데이터 함수가 실행될 때마다 다시 확인합니다. **DB 쪽 정책이 없으므로 이 확인이 데이터 보호의 핵심**입니다. 데이터 함수는 `src/lib/data/studio.ts` 한곳에 모으고, 모든 함수가 먼저 `requireOperator()`를 부릅니다.
3. 개발·운영 오연결 막기: 각 DB의 `app_meta` 표에 환경 꼬리표(`development` / `production`)를 두고, 앱의 `GOYO_ENV`와 다르면 **쓰기를 모두 막고** 화면 맨 위에 빨간 경고를 띄웁니다(`src/lib/envGuard.ts`). 개발 환경이면 "개발 환경" 띠를 띄웁니다.

## 5. 적용 순서(개발 11-25·11-26, 운영 11-26 완료)

1. 운영자가 Supabase 개발 프로젝트(`goyo-studio-dev`)를 만들고 인증에서 회원가입을 끕니다.
2. 운영자 계정을 만듭니다.
3. SQL을 개발 DB에 적용합니다(승인).
4. `operators`에 운영자 id를 한 줄, `app_meta`에 `('env', 'development')`를 한 줄 넣습니다.
5. 로그인 → 운영자만 보이는지, 로그아웃·다른 계정은 막히는지, 공개 키로 표를 읽으면 거부되는지 확인합니다.
6. 운영 DB(`goyo-studio-prod`)에도 같은 순서로(꼬리표는 `production`): 0001 → `app_meta` → `operators` → 0002.
7. 새 마이그레이션은 개발 DB에 먼저 적용·확인한 뒤 운영 DB에 적용합니다(각각 운영자 승인).
