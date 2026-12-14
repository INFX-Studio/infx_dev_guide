# INFX Glossary 가이드

inFX 사내 용어·약어를 ShotGrid 한 곳에 모아 두고, 여러 앱이 같은 용어 사전을 공동으로 활용하기 위한 규칙.

## 1. 개요

1. 용어 사전 원본은 ShotGrid `INFX Glossary` entity 하나로 통일
2. 관리자가 ShotGrid에서 단어, 문장, 숙어, 약어를 등록
3. 각 앱은 용어 사전을 읽기만 함. 앱 코드 안에 용어 목록을 따로 하드코딩 금지
4. 등록된 용어가 앱 화면 본문에 나오면 점선 밑줄로 표시하고, 클릭 시 설명 팝오버 표시
5. 최초 적용 대상: INFX 파이프라인 워크플로우 페이지(`INFX_PIPELINE_WORKFLOW_GUIDE_plan.md` 3.4절)

## 2. ShotGrid 스키마

### 2.1 Entity

| 항목 | 값 |
| --- | --- |
| Entity type | `CustomNonProjectEntity27` |
| 표시 이름 | `INFX Glossary` |
| 구분 | Non Project Entity. 프로젝트와 무관한 전사 공용 |

- 여러 툴이 함께 쓰는 entity이므로 서비스 접두어(`Works` 등) 대신 `INFX` 접두어 사용

### 2.2 필드

| 표시 이름 | field code | 형식 | 필수 | 용도 |
| --- | --- | --- | --- | --- |
| INFX Glossary Name | `code` | Text (기본 필드) | 필수 | 대표 표기. 화면에 표시되는 용어 이름 |
| Term Type | `sg_term_type` | List: `단어`, `문장`, `숙어`, `약어` | 필수 | 용어 구분 |
| Summary | `sg_summary` | Text | 필수 | 한 줄 요약 |
| Description | `description` | Text (기본 필드) | 선택 | 자세한 설명. 여러 줄 허용 |
| Aliases | `sg_aliases` | Text | 선택 | 같은 뜻의 다른 표기. 쉼표(`,`) 구분 |

- `sg_status_list`는 사용하지 않음. 등록된 레코드는 모두 유효한 용어로 취급
- 용어를 더 이상 쓰지 않으면 레코드 삭제(retire)

## 3. 관리자 등록 규칙

1. `code`: 사내에서 가장 많이 쓰는 표기 1개. 예: `턴오버`
2. `sg_term_type`: 아래 기준으로 선택
   - `단어`: 하나의 낱말. 예: `턴오버`, `플레이트`
   - `문장`: 여러 낱말로 된 표현. 예: `샷 브레이크 다운`
   - `숙어`: 사내 관용 표현. 예: `컨펌 받다`
   - `약어`: 영문 약자. 예: `EDL`, `TD`
3. `sg_summary`: 50자 이내 한 줄. 개조식·명사형 종결. 용어를 처음 보는 사람이 바로 이해하는 수준으로 작성
4. `description`: 정의, inFX 파이프라인에서의 위치, 관련 산출물·담당 부서, 주의 사항 순서로 작성. 개조식·명사형 종결
5. `sg_aliases`: 영문 표기, 띄어쓰기 변형, 약어 등 본문에서 함께 찾을 표기를 쉼표로 구분해 입력
   - 예: `Turnover, Turn Over, 턴 오버`
6. 중복 금지: 한 레코드의 `code`·`sg_aliases` 표기가 다른 레코드의 `code`·`sg_aliases`와 겹치지 않도록 등록 전 검색으로 확인
7. 너무 흔한 일반 낱말(예: `작업`, `파일`)은 등록 금지. 본문 대부분이 밑줄로 덮여 가독성이 떨어지기 때문

## 4. 앱 활용 가이드라인

### 4.1 데이터 조회

1. 조회 필드: `id`, `code`, `sg_term_type`, `sg_summary`, `description`, `sg_aliases`, `updated_at`
2. 필터 없이 전체 조회. 레코드 수가 적은 전사 공용 사전이므로 한 번에 받아 앱에서 매칭
3. 캐시 필수. ShotGrid를 화면마다 직접 조회 금지
   - 웹(INFX Works 등): 서버가 조회해 Redis에 캐시하고 브라우저에는 JSON API로 전달. 브라우저에 ShotGrid 키·접속 정보 노출 금지
   - 데스크톱·DCC 툴: 앱 시작 시 1회 조회 후 메모리 캐시
   - 캐시 유효 시간 10분 기준. 관리자 등록 후 최대 10분 안에 반영
4. 조회 실패 시 용어 표시만 생략하고 본문은 정상 표시. 용어 사전 때문에 화면이 깨지거나 멈추면 안 됨

### 4.2 매칭 표기 만들기

1. 레코드마다 매칭 표기 목록 = `code` + `sg_aliases` 분리 결과
2. `sg_aliases` 분리 규칙
   1. 쉼표(`,`) 기준으로 나눔
   2. 각 항목의 앞뒤 공백 제거
   3. 빈 항목은 무시
   4. 같은 레코드 안의 중복 표기는 1개로 합침
3. 예시

```python
def split_aliases(value):
    """sg_aliases 값을 매칭 표기 목록으로 변환한다."""
    result = []
    for item in (value or '').split(','):
        item = item.strip()
        if item and item not in result:
            result.append(item)
    return result
```

### 4.3 본문 매칭 규칙

1. 긴 표기 우선. 여러 표기가 같은 위치에서 겹치면 가장 긴 표기 하나만 표시. 예: `샷 브레이크 다운`이 `샷`보다 우선
2. 이미 표시된 구간과 겹치는 짧은 표기는 표시하지 않음
3. 영문은 대소문자 구분 없이 매칭하고, 앞뒤가 영문·숫자인 경우는 제외(단어 경계). 예: `TD`는 `TDS` 안에서 매칭하지 않음
4. 한글은 조사가 붙어도 매칭. 예: `턴오버가`, `턴오버를`의 `턴오버`
5. 같은 텍스트 묶음(문단, 노드 이름 1개, 팝오버 설명 1개 등)에서 같은 레코드는 처음 나온 위치 1회만 표시. 반복 밑줄로 본문이 산만해지는 것 방지
6. 매칭 제외 영역: 입력창, 버튼, 링크, 코드 블록, 이미 다른 팝오버가 연결된 요소, 용어 팝오버 내부

### 4.4 표시와 동작

1. 매칭된 용어에 점선 밑줄 표시
2. hover 시 커서를 손가락 모양(`cursor: pointer`)으로 변경
3. 클릭 시 팝오버 표시. 다른 페이지로 이동하지 않음
4. 팝오버 표시 내용
   1. `code` (제목)
   2. `sg_term_type` (작은 라벨)
   3. `sg_summary`
   4. `description` (있을 때만, 줄바꿈 유지)
   5. `sg_aliases` 분리 결과 (있을 때만, "다른 표기"로 표시)
5. 팝오버는 바깥 클릭, `Esc`, 다른 용어 클릭 시 닫힘. 한 번에 하나만 표시
6. 키보드 접근: 용어 요소를 `button` 역할로 두고 `Tab` 이동과 `Enter`·`Space`로 열기
7. 앱별 다이어그램 노드 팝오버 등 기존 팝오버와 겹치지 않게 용어 팝오버는 클릭으로만 열림

### 4.5 앱별 적용 현황

| 앱 | 적용 범위 | 상태 |
| --- | --- | --- |
| INFX 파이프라인 워크플로우 페이지 | 노드 이름(하위 화면이 있는 노드 제외), 노드 팝오버 설명 | 적용 (2026-12-14) |

### 4.6 INFX Works 조회 API

| 항목 | 내용 |
| --- | --- |
| URL | `GET /api/glossary/terms` |
| 인증 | 로그인 필요. 비로그인 401 |
| 캐시 | Redis key `sg:glossary:terms`, 600초 |
| 응답 | `{'status': True, 'data': {'terms': [{'id', 'name', 'type', 'summary', 'description', 'aliases'}]}}` |
| 구현 | `project_timelog_web/backend/timelog/glossary_service.py`, `api_views_glossary.py` |

- `name`은 `code`, `type`은 `sg_term_type`, `summary`는 `sg_summary`, `aliases`는 4.2절 규칙으로 분리한 목록
- `code`가 빈 레코드는 응답에서 제외

- 새 앱에 적용하면 위 표에 행 추가

## 5. 변경 이력

| 날짜 | 내용 |
| --- | --- |
| 2026-12-14 | 파이프라인 워크플로우 페이지 적용, INFX Works 조회 API(4.6절) 추가 |
| 2026-12-14 | 최초 작성. `CustomNonProjectEntity27`(`INFX Glossary`) 및 필드 생성, 앱 활용 가이드라인 작성, `턴오버` 등록 |
