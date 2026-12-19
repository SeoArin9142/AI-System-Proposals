# 사내 폐쇄망 LLM 구축 계획·견적

50인 이하 방산 SW 기업이 **사내 폐쇄망에서 쓸 LLM 서버를 자체 구축**하기 위한 계획서와 예산 구간별 견적입니다.
대표 / 실무자가 README만 읽고도 방향과 금액을 파악할 수 있게 정리했습니다.

## 사내 폐쇄망 LLM 구축 계획·견적 (2026-12)

> 모든 가격은 **2026-12-18 조회 시세(1달러 = 1,330원)** 이며 대략값입니다. GPU·메모리 값이 수시로 바뀌므로 실제 견적과 다를 수 있습니다. "추정" 표시 품목은 업체 견적으로 확정해야 합니다.

### 결론

- **권장: B안** — RTX PRO 6000 Blackwell Max-Q 96GB 1장 + EPYC 4585PX 서버, 부가세 포함 **약 4,025만원** (5,000만원 한도에서 약 975만원 남음)
- GPU는 **1장으로 시작해 최대 2장(192GB)** 까지 증설 (E안)
- 모델: 꾸준히 새 버전이 나오는 **Gemma 4 31B** 를 기본 후보로, gpt-oss-120b(속도 비교)·Muse Glimmer 30B·Devstral Small 2(코딩 보조)와 파일럿에서 비교해 확정 (모두 Apache 2.0). 중국계 모델은 1단계에서 제외
- 현재 쓰는 Claude Team 은 유지하고, 사내 LLM 은 **외부로 보낼 수 없는 자료를 다루는 도구**로 씀

### 예산 구간별 구성안

단위: 만원, 부가세 포함

| 안 | 한도 | 구성 | 총액 | 동시 처리 |
| :---: | ---: | --- | ---: | :---: |
| A | 3,000 | 미니PC 4대 | 2,761 | 대당 1~3건 |
| **B** | 5,000 | **GPU 1장 + EPYC (권장)** | **4,025** | 10~20건 |
| C | 5,000 | GPU 1장 + TR PRO | 4,841 | 10~20건 |
| D | 6,000 | C + 기업용 SSD·보증 | 5,325 | 10~20건 |
| E | 7,000 | GPU 2장 + EPYC | 6,632 | 20~40건※ |
| F | 10,000 | GPU 2장 + TR PRO | 8,779 | 20~40건※ |

- **GPU**: RTX PRO 6000 Blackwell Max-Q 96GB. **EPYC**: EPYC 4585PX + 메모리 128GB(비ECC). **TR PRO**: Threadripper PRO 9955WX + ECC 메모리 128GB(F안은 256GB). **미니PC**: Ryzen AI Max+ PRO 395, 128GB.
- D안은 C안에 기업용 SSD 와 업체 통합 보증을 더한 구성입니다. 총액은 만원 미만 반올림이며, 원 단위 금액은 [견적서](docs/closed-network-llm-quote-2026-12.md)에 있습니다.
- 동시 처리는 추정이며 gpt-oss-120b, 요청당 문맥 32K 기준입니다. ※ 같은 모델을 두 장에 올릴 때의 값이며, 장마다 다른 모델을 올리면 모델당 10~20건입니다.

성능이 달라지는 지점은 약 4,000만원(GPU 1장)과 약 6,600만원(GPU 2장) 두 곳이며, 6,000만원으로는 GPU 2장 구성이 되지 않습니다.

### 문서

- [대표 보고자료 (요약)](docs/closed-network-llm-report-2026-12.md)
- [구축 계획서 (본문)](docs/closed-network-llm-plan-2026-12.md)
- [견적서 (안별 품목표)](docs/closed-network-llm-quote-2026-12.md) · [CSV](docs/closed-network-llm-quote-2026-12.csv)
- [작업 인계 기록](worklogs/2026-12-20-closed-network-llm-handoff.md)

## MISRA 규칙 카드 (2026-05 작성, 유지)

사내 LLM 이 정적분석 지적을 고칠 때 찾아 쓸 **수정 방식 모음집**의 출발점입니다. 인터넷망에서 만들어 반입하고 사내 문서 검색에 올리는 용도입니다.

- [전체 규칙 리스트](knowledge/rule-catalog.md)
- [C 규칙 카드 (MISRA C 2012: 158 Rules + 17 Directives)](knowledge/rules/c/README.md) · [C++ (MISRA C++ 2008)](knowledge/rules/cpp/README.md) · [Java (CERT Java)](knowledge/rules/java/README.md)
- [Reviewer benchmark 구조 (C)](knowledge/examples/c/README.md) · [C++](knowledge/examples/cpp/README.md) · [Java](knowledge/examples/java/README.md)
- [규칙/예제 템플릿 안내](templates/README.md)
- [폐쇄망 반입용 pack 구조](pack/README.md) · [pack 생성 스크립트](scripts/build_pack.py) · 검증 스크립트 [규칙 JSON](scripts/validate_rule_json.py) / [benchmark JSONL](scripts/validate_benchmark_jsonl.py) / [pack](scripts/validate_pack.py)

## 이전 검토안

2026-05 의 구축 방식 3안 비교(완전 폐쇄형 / 외부망 연계형 / 하이브리드형) 문서와 발표자료는 가격·모델 정보가 오래되어 저장소에서 내렸습니다.
필요하면 [2026-05 검토안 시점의 저장소](https://github.com/SeoArin9142/AI-System-Proposals/tree/9fa49b8)에서 볼 수 있습니다.
