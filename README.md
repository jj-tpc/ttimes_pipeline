# ttimes_pipeline

입력 파일(docx/rtf/txt)을 읽어 기계적으로 1/N 청킹 후 OpenAI(LangChain)로 병렬 처리하는 Jupyter 노트북 파이프라인.

## 사전 준비

1. [uv](https://docs.astral.sh/uv/) 설치
2. 의존성 동기화
   ```bash
   uv sync
   ```
3. `.env` 파일 생성 후 OpenAI API 키 설정
   ```
   OPENAI_API_KEY=sk-...
   ```
4. 처리할 파일을 `data/input/` 에 배치

## 실행

```bash
uv run jupyter lab notebooks/pipeline.ipynb
```

또는 VS Code 등에서 노트북을 열고 `.venv` 커널을 선택한 뒤 위에서부터 순서대로 셀 실행.

결과는 `data/output/result.txt` 에 저장됩니다.

## 설정 포인트 (노트북 상단)

| 변수 | 설명 |
|---|---|
| `N_CHUNKS` | 입력을 몇 개의 청크로 나눌지 |
| `CHUNK_MODE` | `"chars"`: 전체 글자 수 기준 기계적 1/N 분할 (문장 중간도 잘림) / `"dialogue"`: 빈 줄로 구분된 대사 블록 단위 1/N 분할 (블록은 쪼개지 않음) |
| `input_path` | 입력 파일 경로 (기본 `data/input/textdata.txt`) |
| `SYSTEM_PROMPT` | LLM 시스템 프롬프트 |

## 파이프라인 흐름

1. 입력 파일 로드
2. `N_CHUNKS` × `CHUNK_MODE` 에 따라 청킹
3. LLM 체인 구성 (OpenAI `gpt-4o-mini`, `prompt_cache_key` 지정으로 prompt caching 활용)
4. **Warmup 패턴으로 실행**: 첫 청크는 `invoke` 로 순차 실행해 prompt cache 를 populate, 나머지는 `batch()` 로 동시 실행
5. 결과를 입력 순서대로 조합하여 저장

## 디렉토리 구조

```
ttimes_pipeline/
├── data/
│   ├── input/              # 입력 파일
│   └── output/             # 처리 결과
├── notebooks/
│   └── pipeline.ipynb      # 메인 파이프라인
├── pyproject.toml
└── .env                    # OPENAI_API_KEY (직접 생성)
```
