# INFX AI API 가이드

사내 AI 모델 `INFX-Code`(qwen3.8 기반, vLLM 서비스)를 코드에서 호출하는 방법입니다.

---

## 1. 개요

| 항목 | 값 |
| --- | --- |
| Base URL | `http://192.168.10.17:8080/v1` |
| Model | `INFX-Code` (대소문자 구분) |
| API 형식 | OpenAI 호환(기본), Anthropic Messages 호환 |
| 인증 | `Authorization: Bearer <API key>` |
| 접속 허용 IP | `192.168.20.95`(gmdirect), `192.168.10.38`(Validuck), AI 서버 자신 |
| Context | 입력과 출력 합계 최대 131,072 토큰 |
| 동시 처리 | 2건 (초과 요청은 대기) |
| 이미지 입력 | 요청당 최대 2장, 동영상 불가 |
| Embedding | 지원하지 않음 (`/v1/embeddings` 없음) |
| 최신 사용법 | `http://192.168.10.17:8080/v1/help` (Markdown, API key 불필요) |
| 전체 명세 | `http://192.168.10.17:8080/openapi.json` |
| 문의 | 기경훈 TD (API key 발급, 접속 IP 허용, 장애) |

> 📌 **참고**: 서버 구성이 바뀌면 `/v1/help`가 먼저 갱신됩니다. 이 문서와 내용이 다르면 `/v1/help`를 따르십시오.

> ⚠️ **주의**: 이전의 Gemma 4 + Open WebUI + 8081 FastAPI 구성은 더 이상 사용하지 않습니다.

---

## 2. 사용 규칙

1. API key는 코드, 문서, git, 메신저에 남기지 않습니다. 환경변수 `INFX_CODE_KEY`에서 읽습니다.
2. 무검열 모델이므로 일반 사용자에게 직접 노출하는 서비스에 연결하지 않습니다.
3. 서버는 대화를 기억하지 않습니다. 이어지는 대화는 이전 메시지를 `messages`에 매번 포함합니다.
4. 아래 4절의 endpoint만 사용합니다.
5. 응답은 부정확할 수 있습니다. 생성된 코드와 명령은 실행 전에 검토합니다.
6. 동시 처리가 2건뿐이므로 대량 작업은 순차 호출하거나 batch endpoint를 씁니다.

---

## 3. API key 설정

### Windows (영구 설정)

```powershell
setx INFX_CODE_KEY "<발급받은 API key>"
```

> ⚠️ **주의**: `setx`는 이미 열린 터미널과 실행 중인 프로세스에는 반영되지 않습니다. 새 터미널을 열고 프로그램(예: 밸리덕)을 다시 실행해야 합니다.

### 현재 터미널에만 적용

```powershell
$env:INFX_CODE_KEY = "<발급받은 API key>"
```

### 연결 확인

```powershell
curl.exe -i http://192.168.10.17:8080/v1/models -H "Authorization: Bearer $env:INFX_CODE_KEY"
```

| 결과 | 의미 |
| --- | --- |
| `200` + 모델 목록 | 정상 |
| `{"error":"Unauthorized"}` / `401` | API key 누락 또는 오류 |
| Timeout, 접속 불가 | 허용되지 않은 IP이거나 서버 중지 |

---

## 4. Endpoint

| Endpoint | 용도 |
| --- | --- |
| `POST /v1/chat/completions` | 대화(기본 권장), 이미지, 도구, JSON 출력 |
| `POST /v1/chat/completions/batch` | 여러 대화를 한 번에 처리 |
| `POST /v1/responses` | OpenAI Responses 방식 |
| `POST /v1/completions` | 텍스트·코드 이어쓰기 |
| `POST /v1/messages` | Anthropic Messages 방식 |
| `POST /v1/messages/count_tokens` | 대화 토큰 수 계산 |
| `GET /v1/models` | 모델 조회 |
| `GET /v1/help` | 사용 가이드 (API key 불필요) |
| `POST /tokenize` | 텍스트 토큰 수 계산 |
| `GET /health` | 서버 상태 확인 |

---

## 5. 호출 방법

### Thinking(추론) 설정

- 기본값은 활성입니다. 추론 내용은 `message.reasoning`에 담기고 `max_tokens`를 함께 소모합니다.
- 분류·요약·판정 같은 단순 작업은 body에 `"chat_template_kwargs": {"enable_thinking": false}`를 넣어 끕니다.
- 복잡한 작업은 활성 상태로 두고 `max_tokens`를 넉넉히 지정합니다.

### Python + requests (flova 권장)

flova·밸리덕 코드에서는 추가 의존성 없이 `requests`로 호출합니다.

```python
import os

import requests

BASE_URL = 'http://192.168.10.17:8080/v1'
MODEL = 'INFX-Code'


def chat(content: str, system: str | None = None, timeout: int = 120) -> str:
    messages = [{'role': 'system', 'content': system}] if system else []
    messages.append({'role': 'user', 'content': content})
    response = requests.post(
        f'{BASE_URL}/chat/completions',
        headers={'Authorization': f'Bearer {os.environ["INFX_CODE_KEY"]}'},
        json={
            'model': MODEL,
            'messages': messages,
            'max_tokens': 1500,
            'temperature': 0,
            'chat_template_kwargs': {'enable_thinking': False},
        },
        timeout=timeout,
    )
    response.raise_for_status()
    choice = response.json()['choices'][0]
    if choice.get('finish_reason') == 'length':
        raise RuntimeError('응답이 max_tokens에서 잘렸습니다.')
    return choice['message']['content']
```

### JSON 출력 (구조화된 응답)

결과를 코드에서 파싱해야 하면 `response_format`으로 JSON schema를 강제합니다.

```python
schema = {
    'type': 'object',
    'required': ['items'],
    'properties': {'items': {'type': 'array', 'items': {
        'type': 'object', 'required': ['id', 'reason'],
        'properties': {'id': {'type': 'integer'}, 'reason': {'type': 'string'}},
    }}},
}
body['response_format'] = {'type': 'json_schema', 'json_schema': {'name': 'result', 'schema': schema}}
```

> 💡 **팁**: 입력 항목에 정수 id를 붙이고 id로만 답하게 하면, 모델이 경로·이름을 잘못 옮겨 쓰는 문제를 막을 수 있습니다. 입력에 없는 id는 무시합니다.

### 선택지 제한

```python
body['structured_outputs'] = {'choice': ['참', '거짓']}
```

### Batch

```python
response = requests.post(
    f'{BASE_URL}/chat/completions/batch',
    headers={'Authorization': f'Bearer {os.environ["INFX_CODE_KEY"]}'},
    json={'model': MODEL, 'max_tokens': 500, 'chat_template_kwargs': {'enable_thinking': False},
          'messages': [[{'role': 'user', 'content': '질문 1'}],
                       [{'role': 'user', 'content': '질문 2'}]]},
    timeout=300,
)
for choice in response.json()['choices']:
    print(choice['index'], choice['message']['content'])
```

### OpenAI SDK / Anthropic SDK / curl

- OpenAI SDK: `OpenAI(base_url='http://192.168.10.17:8080/v1', api_key=os.environ['INFX_CODE_KEY'])`, vLLM 전용 값은 `extra_body`에 넣습니다.
- Anthropic SDK: `Anthropic(base_url='http://192.168.10.17:8080', auth_token=os.environ['INFX_CODE_KEY'])` - `base_url`에 `/v1`을 넣지 않고, `api_key` 대신 `auth_token`을 씁니다(`x-api-key` 헤더는 인증되지 않음).
- 이미지 입력, tool calling, streaming, Responses 예제는 `/v1/help`를 참고합니다.

### 앱 연결 (Qwen Code 등 OpenAI 호환 앱)

```powershell
$env:OPENAI_BASE_URL = "http://192.168.10.17:8080/v1"
$env:OPENAI_API_KEY  = $env:INFX_CODE_KEY
$env:OPENAI_MODEL    = "INFX-Code"
qwen
```

---

## 6. 주요 파라미터

| 파라미터 | 용도 |
| --- | --- |
| `max_tokens` | 최대 출력 토큰 (Responses는 `max_output_tokens`) |
| `temperature`, `top_p` | 무작위성 조절. 판정·분류는 `0` 권장 |
| `stop` | 지정 문자열에서 생성 중단 |
| `seed` | 재현성 향상 |
| `presence_penalty`, `frequency_penalty` | 반복 억제 |
| `stream` | 실시간 출력 |
| `top_k`, `min_p`, `repetition_penalty` | vLLM 확장 (OpenAI SDK는 `extra_body`) |

---

## 7. 오류 대응

| 증상 | 원인과 조치 |
| --- | --- |
| Timeout, 접속 불가 | 허용되지 않은 IP이거나 서버 중지 상태입니다. 문의처에 확인합니다. |
| 응답이 늦음 | 동시 처리 2건을 넘으면 대기합니다. timeout을 늘리고 동시 호출을 줄입니다. |
| `401` | API key와 `Authorization: Bearer` 헤더를 확인합니다. 환경변수를 설정한 뒤 프로세스를 다시 실행했는지 확인합니다. |
| `404` | 경로와 모델명 `INFX-Code`를 확인합니다. |
| `400` | 요청 형식과 토큰 한도를 확인합니다. |
| `content`가 비어 있음 | `tool_calls`를 확인합니다. 없으면 추론이 `max_tokens`를 소진한 것이므로 값을 늘리거나 thinking을 끕니다. |
| `finish_reason: length` | 출력이 잘렸습니다. `max_tokens`를 늘립니다. |
| `5xx` | 잠시 후 다시 시도하고, 계속되면 문의처에 알립니다. |

> 🔥 **경고**: AI 서버 장애가 본 기능을 멈추게 해서는 안 됩니다. 보고·알림에 AI 판단을 덧붙이는 기능은, 실패하면 AI 내용 없이 원래 동작을 그대로 수행하고 실패 사실만 표기·기록하도록 설계합니다.

---

## 8. 사용 사례

| 기능 | 위치 | 내용 |
| --- | --- | --- |
| 파일 삭제 체커 AI 검토 | `flova/utils/file_deletion_checker/ai_review.py`, `validuck/plugins/file_deletion_checker.py` | 매시 삭제 요약 보고에서 복구 확인이 필요해 보이는 삭제 항목을 골라 'AI 검토 권장' 목록으로 덧붙임. JSON schema 출력, id 응답, 200건 단위 분할, 실패 시 'AI 판단 실패' 표기 |
| INFX Works AI 진단 | `project_timelog_web/backend/ai_diagnosis/`, `project_timelog_web/desktop/src/main/ai-diagnosis/` | 트레이 메뉴 'AI 진단'에서 해당 PC를 대화형으로 점검. 웍스 서버가 중계(API key는 서버 `backend/.infx_api_key`), tool calling으로 읽기·쓰기 도구 실행, `sg_infx_code_admin` 관리자만 사용. 상세는 `project_timelog_web/SG_AMI_INTEGRATED.md` 8.6절 |

---

## 변경 이력

- 2026-11-27: 최초 작성 (`INFX-Code`, 8080 vLLM 직접 서비스 기준)
- 2026-12-12: 사용 사례에 INFX Works AI 진단 추가, 접속 허용 IP에 웍스 서버(`192.168.10.27`) 추가 필요
- 2026-12-14: API key 환경변수 이름을 `INFX_API_KEY`에서 `INFX_CODE_KEY`로 변경
