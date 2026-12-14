# nk-sanctions-analysis — UN 대북제재와 북한 대응 분석

UN 안보리 대북제재 결의안 시점을 기준으로 북한의 무역 변화와 국내 언론 보도 경향을 분석한 연구 프로젝트입니다.

- 부산소프트웨어마이스터고등학교 임베디드과 이정우, 박성준
- 지도교사: 박지혜

## 데이터

| 데이터 | 출처 | 규모 |
|---|---|---|
| 뉴스 기사 (동아·조선·한겨레, 2006~2026) | BIGKINDS | 133,285건 |
| 기사 키워드 / 특성(인물·기관명) | BIGKINDS | 약 2,940만 / 285만 행 |
| 북한 대상 월별 무역 (HS 8개 품목) | UN Comtrade API | 62,356행 |

데이터는 SQLite DB(`nk_paper 진.db`, 약 1.1GB)에 저장되어 있습니다. 용량 때문에 저장소에는 포함하지 않았습니다.

## 파일 구성

| 파일 | 내용 |
|---|---|
| `notebooks/01_DB구축_언론사등록.ipynb` | DB 스키마 생성, 기사·키워드 적재, Comtrade 무역 데이터 수집, 제재 시점별 이상치 그래프 |
| `notebooks/02_품목별_무역그래프.ipynb` | HS 코드별(귀금속·무기·석탄·수산물 등) 제재 전후 월별 수출입 그래프 |
| `notebooks/03_제재_무역변화_분석.ipynb` | 제재 결의안 입력, 결의안별 무역 변화 분석·시각화 |
| `ollama.py` | 로컬 LLM(Ollama, qwen2.5:7b)으로 기사를 4개 대분류·11개 소분류로 분류 |
| `troubleshooting_methodology.md` | 분류 파이프라인 구축 중 문제 해결 기록 |

## 분류 체계

| 대분류 | 소분류 |
|---|---|
| 대외 행동 | 도발 / 외교 / 불법 외화 획득 |
| 경제적 영향 | 내부 경제 / 에너지·자원 / 식량·물가 |
| 내부 동향 | 정책 변화 / 정치·권력 |
| 해당없음 | 해당없음 |

## 실행

```bash
pip install requests pandas matplotlib comtradeapicall
ollama pull qwen2.5:7b
python3 ollama.py           # 이어서 분류
python3 ollama.py --reset   # 처음부터 다시 분류
```

`ollama.py`의 `DB_PATH`를 DB 파일 위치에 맞게 바꾸세요. Comtrade 데이터 수집에는 API 키가 필요합니다(`COMTRADE_API_KEY` 환경변수).
