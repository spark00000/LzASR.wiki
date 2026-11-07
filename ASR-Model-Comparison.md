# LzASR — ASR 정확도·성능 통합 비교

> **판정: 영어 FLEURS test 부분표본 40개 발화에서 8개 모델 실제 GPU 인식 PASS. 전체 공식 테스트셋의 승자 확정은 미완료입니다.** 번역이나 자막 타임스탬프 품질이 아니라 **원문 음성 인식 텍스트의 정확도**를 측정했습니다.

## 전체 언어·모델 통합 실측표 (61건)

공식 FLEURS 기준 SRT와 이미 생성한 모델별 SRT를 재채점했습니다. 언어는 영어 → 한국어 → 독일어 → 기타 언어 순서입니다. 영어 test40은 독립 40발화, 나머지 val7은 연결한 7발화입니다. **서로 다른 언어 또는 WER/CER를 평균하지 마십시오.**

기호 — 는 실제 결과가 없는 미측정을 뜻하며 **지원 불가능 또는 100% 오류가 아닙니다.** 30개 언어의 기준 샘플 중 실제 모델 인식 출력을 가진 언어는 15개입니다.

| ASR 모델·실행 방식 | 영어 (test40 WER) ↓ | 영어 (val7 WER) ↓ | 한국어 (val7 CER) ↓ | 독일어 (val7 WER) ↓ | 체코어 (val7 WER) ↓ | 덴마크어 (val7 WER) ↓ | 그리스어 (val7 WER) ↓ | 스페인어 (val7 WER) ↓ | 프랑스어 (val7 WER) ↓ | 일본어 (val7 CER) ↓ | 네덜란드어 (val7 WER) ↓ | 폴란드어 (val7 WER) ↓ | 포르투갈어 (val7 WER) ↓ | 루마니아어 (val7 WER) ↓ | 러시아어 (val7 WER) ↓ | 스웨덴어 (val7 WER) ↓ | 장편 ChatGPT(부분 WER) ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Whisper turbo | — | 36.28% | 14.64% | 20.59% | — | — | — | — | 11.86% | **2.39%** | — | — | **8.39%** | — | — | — | 31.97% |
| Whisper turbo HF native | 6.24% | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| Whisper large-v3 (chunk) | — | — | 20.08% | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| Whisper large-v3 (native) | 4.91% | 36.28% | 14.44% | — | — | — | — | — | — | 5.57% | — | — | — | — | — | — | 39.65% |
| BuzzASR Korean (existing) | — | — | 26.78% | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| BuzzASR Korean beam5 (chunk) | — | — | **10.25%** | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| BuzzASR Korean beam5 (native) | — | — | 87.03% | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| Nemotron 3.5 streaming | 10.48% | — | 16.32% | — | — | — | — | — | — | — | — | — | — | — | — | — | 40.29% |
| Qwen 0.6B | 4.91% | 23.01% | 26.78% | 11.76% | — | — | — | — | 18.56% | 14.32% | — | — | 23.78% | — | — | — | 43.19% |
| Qwen 1.7B (legacy) | — | 22.12% | 21.76% | 10.29% | — | — | — | — | 9.28% | 11.94% | — | — | 11.19% | — | — | — | 37.50% |
| Qwen 1.7B (HF native) | **4.01%** | — | 12.76% | — | — | — | — | — | — | — | — | — | — | — | — | — | 33.17% |
| Granite 470M | 7.25% | 11.50% | — | **5.15%** | — | — | — | **3.33%** | 22.16% | 4.51% | — | — | 17.48% | — | — | — | 31.51% |
| Granite 2B | 6.91% | **9.73%** | — | **5.15%** | — | — | — | 5.56% | **3.61%** | 3.71% | — | — | 15.38% | — | — | — | 49.28% |
| Parakeet v3 | 5.46% | 57.52% | — | 8.09% | 14.66% | 38.26% | 31.40% | **3.33%** | 9.28% | — | 13.51% | 17.24% | 11.19% | 33.70% | 18.64% | 20.27% | 31.59% |
| Fun-ASR 800M | — | — | 41.21% | — | — | — | — | — | — | — | — | — | — | — | — | — | — |

**실측 61건 · 모델 실행 방식 15종 · 실측 언어 15종 · 기준 샘플만 있는 미측정 언어 15종.**


---



### 장편 ChatGPT reference — 부분 전사·상대 WER (PARTIAL)

- **참조 기준:** ChatGPT Windows 앱의 실제 **음성 입력(받아쓰기)** 기능에 영상에서 추출한 음성을 전달하여 반환받은 텍스트만 사용했습니다. FFmpeg의 오디오 추출·형식 변환만 이용했고, Whisper·Qwen 등 **어떤 로컬 ASR 모델도 ChatGPT reference 제작에 사용하지 않았습니다.**
- **완료 범위:** 전체 오디오 약 02:37:54 중 **00:00:00~00:37:45**, ChatGPT 전사 5개 구간, 영어 NFKC 정규화 후 **2,656단어**. 실제 참고 텍스트는 공개 저장소가 아닌 로컬 비공개 테스트 디렉터리에 보존했습니다.
- **미완료 범위:** **00:37:45~02:37:54**. 이후 ChatGPT 음성 입력이 빈 결과를 반복 반환했고, 이전에 성공했던 26초 양성 대조 입력도 빈 결과를 반환하여 추가 전사를 정답으로 간주할 수 없습니다. 서비스 측 정확한 원인은 확인되지 않았습니다. 미완성 구간을 로컬 모델의 전사로 대체하지 않았습니다.
- **오디오·타임스탬프 한계:** 기존 MP3는 영상에서 추출한 **전체 오디오 트랙**이며 음악과 효과음이 섞여 있습니다. 별도 보컬·대사 분리는 완료되지 않았습니다. 5개 SRT cue는 입력 조각의 시간 경계일 뿐, 자막 한 문장별 정밀 타임스탬프 검증이 아닙니다.
- **측정 방식:** 동일한 5개 시간 창에서 로컬 모델 SRT cue의 중앙 시점으로 대응시키고, NFKC·대소문자 통일·문장부호 및 기호 제외 후 각 구간의 단어 레벤슈타인 편집거리를 합산했습니다. 분모는 ChatGPT 부분 전사의 2,656단어입니다. WER는 **ChatGPT 부분 전사에 대한 상대 오류율**로, 전체 길이의 WER나 절대 정답률을 뜻하지 않습니다.

| 로컬 모델 (기존 출력) | ChatGPT reference 부분 WER ↓ | 편집 오류 / 2,656단어 |
|---|---:|---:|
| Granite Speech 5.0 470M TurboCTC | **31.51%** | 837 |
| Parakeet TDT 0.6B v3 | 31.59% | 839 |
| Whisper large-v3-turbo 기존 실행기 | 31.97% | 849 |
| Qwen3-ASR 1.7B HF 네이티브 | 33.17% | 881 |
| Qwen3-ASR 1.7B 기존 실행기 | 37.50% | 996 |
| Whisper large-v3 네이티브 | 39.65% | 1,053 |
| Nemotron 3.5 Streaming 0.6B | 40.29% | 1,070 |
| Qwen3-ASR 0.6B | 43.19% | 1,147 |
| Granite Speech 5.0 2B | 49.28% | 1,309 |

**판정:** 장편 전체에 대한 ChatGPT reference 생성과 WER 비교는 **FAIL/PARTIAL**입니다. 로컬 Qwen으로 만든 기존 자동 기준은 ChatGPT reference가 아니므로 현재 점수에서 제외했습니다. 과거 지표와 기준은 Git 이력으로 복원할 수 있으며 새 표의 수치와 비교하지 마십시오. 원음의 사람이 확인한 정답 전사가 아니므로 ChatGPT 부분 전사에도 누락이나 오인식이 있을 수 있습니다.

### 전체 장편 영상 기준 모델 선정 게이트 — 아직 미완료

- **ChatGPT 기준점 = 100:** 전체 02:37:54(9,474초)의 ChatGPT 자체 받아쓰기 결과를 기준 단어열로 삼으며 실제 인식 정확도 100%라는 뜻이 아닙니다.
- **로컬 모델별 상대 점수 = 100 − 전역 WER(%):** 전체 Reference N과 동일 영상 범위의 9개 로컬 후보 SRT를 정규화·비교하여 S/D/I/N을 재현한 뒤 전체 WER 최소 모델을 선정합니다.
- **현재 결과 = 전 모델 전체 WER 미산출, 최적 모델 미선정:** ChatGPT Reference는 37분 45초만 확보했습니다. 일부 로컬 후보의 마지막 cue가 02:28~02:30에서 끝나기 때문에 나머지 구간의 실제 발화·무음을 확인해야 합니다. 기존 부분표본 순위로 최종 모델을 선정하지 않습니다.
- **인수 조건:** ChatGPT 전체 구간 전사, 청크 경계 중복·누락 검증, 후보별 실제 오디오 전체 커버리지, 동일 WER 정규화와 타임스탬프·원본 해시 검증입니다. 로컬 ASR을 ChatGPT Reference 작성에 사용하지 않습니다.
- **개별 9개 후보 SRT 범위·누락 점검표:** [GitHub 상세 비교 문서](https://github.com/spark00000/LzASR/blob/main/doc/ASR_Model_Comparison_20261106.md)를 참고하십시오.



## 1. 영어 (WER) — ASR 통합 비교

![영어 WER, 한국어 CER, 독일어 WER와 영어 처리시간을 순서대로 나타낸 통합 비교 차트](https://raw.githubusercontent.com/spark00000/LzASR/main/doc/ASR_Integrated_Comparison.svg?sanitize=true)

**영어 정답 897단어 / FLEURS test 40개 독립 발화 / 총 424.02초.** 표와 차트의 언어 표기는 **영어 → 한국어 → 독일어** 순서입니다. 영어·독일어는 WER(단어 오류율), 한국어는 CER(문자 오류율)를 사용하며 모두 **낮을수록 좋습니다**. 서로 다른 언어와 오류 단위를 평균하지 않습니다.

| 순위* | 실제 측정한 영어 모델 및 디코더 | 오류 단어 | 영어 WER ↓ | 총 처리시간** | RTFx** |
|---:|---|---:|---:|---:|---:|
| 1 | **Qwen3-ASR 1.7B, HF 네이티브** | **36 / 897** | **4.01%** | 20.92초 | 20.27× |
| 2= | Qwen3-ASR 0.6B, 원본 런타임 | 44 / 897 | 4.91% | 22.53초 | 18.82× |
| 2= | Whisper large-v3, HF 네이티브 beam=5 | 44 / 897 | 4.91% | 39.50초 | 10.73× |
| 4 | Parakeet TDT 0.6B v3 | 49 / 897 | 5.46% | 8.91초 | 47.59× |
| 5 | Whisper large-v3-turbo, HF 네이티브 beam=5 | 56 / 897 | 6.24% | 12.16초 | 34.87× |
| 6 | Granite Speech 5.0 2B | 62 / 897 | 6.91% | 54.75초 | 7.74× |
| 7 | Granite Speech 5.0 470M TurboCTC | 65 / 897 | 7.25% | **6.26초** | **67.73×** |
| 8 | Nemotron 3.5 Streaming 0.6B | 94 / 897 | 10.48% | 13.30초 | 31.88× |

*순위는 **이번 40발화 부분표본에서 관측한 WER 정렬**입니다. 공식 전체 시험 순위가 아니며 동일 오류율은 공동 순위입니다.

**처리시간·RTFx 해석:** 모델 로딩 시간을 포함한 **단발 wall-clock 측정**입니다. 모두 동일한 GPU에서 실행했지만 엔진·배치 크기·beam·정밀도 설정은 다르므로 **통제된 모델 속도 비교는 아닙니다**. RTFx = 424.02초 ÷ 관측 총시간으로 계산했습니다. 특히 Whisper turbo의 영어 결과는 공식 Hugging Face 네이티브 가중치/실행기로 측정했으며, 별도 Windows 실행 패키지의 결과를 그대로 대표하지 않습니다.

### 1.1. 통계적 불확실성

- 영어 정답 **40개 발화, 897단어**에 대해 단어 단위 Levenshtein 대체·누락·삽입 수를 **발화별로** 계산하고 오류수를 모두 합산했습니다.
- 재현 가능한 난수 시드 20261107로 **발화 40개를 복원추출하는 대응표본 bootstrap 5,000회**를 수행했습니다.
- Qwen3-ASR 1.7B의 WER 관측치 **4.01%**, bootstrap 95% 구간은 **2.33~5.90%**였습니다.
- Whisper large-v3의 WER 관측치 **4.91%**, bootstrap 95% 구간은 **3.03~6.91%**였습니다.
- 두 모델의 오류율 차이(Whisper large-v3 − Qwen 1.7B)는 **+0.89%p**, 대응 bootstrap 95% 구간은 **−0.43~+2.24%p**입니다. **0을 포함하므로 Qwen의 전체 영어 품질 우위를 통계적으로 확정하지 않습니다.**
- 데이터셋의 다른 음성 도메인, 억양, 원음의 잡음 수준, 실제 장편 영상, 반복 GPU 속도는 추가 검증이 필요합니다.

## 2. 한국어 (CER)

**FLEURS ko_kr validation 7개 발화를 연결한 115.48초 별도 표본**입니다. 영어 test의 정규화·표본 수와 다르므로 순위를 합산하지 않습니다.

| 한국어 모델·실행 방식 | CER ↓ | 검증 |
|---|---:|---|
| BuzzASR Korean, beam=5, 청크 | **10.25%** | PASS, 한국어 이번 표본 최저 |
| Qwen3-ASR 1.7B, HF 네이티브 | 12.76% | PASS |
| Whisper large-v3, HF 네이티브 | 14.44% | PASS |
| Whisper large-v3-turbo, 기존 실행기 | 14.64% | PASS, 영어의 HF 네이티브 실행과 구분 |
| Nemotron 3.5 Streaming 0.6B | 16.32% | PASS |
| Qwen3-ASR 1.7B, 기존 실행기 | 21.76% | PASS, 실행 방식 차이 |
| Qwen3-ASR 0.6B | 26.78% | PASS |

BuzzASR의 영어 test 40발화는 **미측정**입니다. Granite Speech 5.0과 Parakeet TDT v3는 이 작업의 한국어 검증 대상으로 사용하지 않았습니다. 한국어 이전 결과의 장문 디코딩 이상 사례는 정상 모델 성능으로 환산하지 않았습니다.

## 3. 독일어 (WER)

**FLEURS de_de validation의 7개 연결 발화**를 사용한 별도 독일어 전사 시험입니다. **영어 test 40개 독립 발화** 및 **한국어 validation 7개 연결 발화**와 표본 구성과 디코딩 조건이 달라 오류율을 합산하거나 국가·언어별 성능을 직접 비교해서는 안 됩니다.

| 독일어 모델 및 실행 방식 | 독일어 WER ↓ | 검증 |
|---|---:|---|
| Granite Speech 5.0 2B | **5.15%** | PASS |
| Granite Speech 5.0 470M TurboCTC | **5.15%** | PASS |
| Parakeet TDT 0.6B v3 | 8.09% | PASS |
| Qwen3-ASR 1.7B 기존 실행기 | 10.29% | PASS, HF 네이티브와 구분 |
| Qwen3-ASR 0.6B 기존 실행기 | 11.76% | PASS |
| Whisper large-v3-turbo 기존 실행기 | 20.59% | PASS, 영어 HF 네이티브와 구분 |

다른 실행 방식에서 독일어 WER를 측정하지 않은 모델은 **미측정**으로 표기합니다. 영어·한국어·독일어의 모델별 결과가 일부 비어 있더라도 누락을 임의로 보간하지 않습니다.

## 4. 공식 데이터 및 재현성

| 항목 | 확인 내용 |
|---|---|
| 공식 데이터셋 | [Google FLEURS](https://huggingface.co/datasets/google/fleurs), CC BY 4.0 |
| 테스트 분할 | en_us test, 전체 647 TSV 행 중 무작위 결정적 선택 40개 |
| 선택 조건 | 서로 다른 전사문 40개, 남성 20개·여성 20개, 시드 20261107 |
| 공식 데이터 리비전 | 70bb2e84b976b7e960aa89f1c648e09c59f894dd |
| 원본 영어 test 오디오 SHA-256 | d9c2e37b41aacd41bc283554a0a82b5476b36887049774ecb2819dcaaa55a356 |
| 원본 영어 test.tsv SHA-256 | 74c046239374deeb60fa63f258f907388093a32bcaa3140965f70ef05c79f7ca |
| 테스트 입력 WAV SHA-256 | b93b181f02a64fb0ff9e977a2e5ca69870631b5be7d055106239ba8746f36734 |
| 공식 정답 기준 SRT SHA-256 | b0254b23c8c6581755922293ab8c0c0c86b53c50b3a6277f1aad14d17e80894c |
| 음성 형식 | 16kHz·모노 WAV, 원본 40발화를 0.5초 무음으로 연결 |
| 인식 방법 | 정답 발화 경계에 맞춰 40개 구간을 각 모델에 **독립적으로** 입력 |
| 평가 지표 | 텍스트 WER, 발화별 편집거리 합 ÷ 정답 단어 수 |
| 결과 저장 형식 | WAV는 공식 평가 입력, 모델 결과와 정답은 SRT만 저장 |
| 중요 제한 | 결과 SRT 시각은 기준 발화 구간을 복사했으므로 **시간 정렬 평가 자료가 아님** |

**선택된 test.tsv 0기준 행 번호 (재현용):**

~~~text
7,12,28,40,63,83,98,109,175,209,210,240,247,257,261,284,286,305,354,365,394,402,433,438,439,444,499,503,510,513,515,545,556,564,576,577,601,624,629,646
~~~

전체 647개 메타데이터 행 중 2개 행은 필드 수가 비정상적이어서 선택 후보에서 제외했습니다. 선정된 40개 원문과 녹음은 공식 배포 아카이브와 대조했고, 기존 평가 SRT·미디어는 덮어쓰지 않았습니다. 공식 출처에서 원문 파일을 다시 받으려면 같은 데이터 리비전과 선택 행 번호를 사용해야 합니다.

### 4.1. 추론 조건

| 모델 계열 | 실제 영어 실행 조건 |
|---|---|
| Qwen3-ASR 1.7B HF | BF16 GPU, English 언어 강제, greedy, 4발화 배치 |
| Qwen3-ASR 0.6B | 기존 공식 런타임, BF16 GPU, English 언어 강제, 최대 4발화 배치 |
| Whisper large-v3 | FP16 GPU, Transformers, English, transcribe, beam=5 |
| Whisper large-v3-turbo | FP16 GPU, 공식 HF 네이티브 가중치, English, transcribe, beam=5 |
| Granite Speech 5.0 2B | BF16 GPU, English 전사 프롬프트, greedy |
| Granite Speech 470M TurboCTC | CUDA, 공식 CTC 생성 |
| Parakeet TDT 0.6B v3 | CUDA, 공식 TDT 생성 |
| Nemotron 3.5 Streaming 0.6B | CUDA RNNT, en-US 프롬프트 |

공식 모델은 [Qwen3-ASR](https://huggingface.co/Qwen/Qwen3-ASR-1.7B-hf), [Whisper large-v3](https://huggingface.co/openai/whisper-large-v3), [Whisper turbo](https://huggingface.co/openai/whisper-large-v3-turbo), [Parakeet TDT v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3), [Granite Speech 5.0](https://huggingface.co/ibm-granite/granite-speech-5.0-2b), [Nemotron 3.5](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) 공식 모델 카드를 참조했습니다.

### 4.2. 로컬 재채점

~~~bat
python -B mod/asr/compare_asr.py --locale en_us
python -B mod/asr/compare_asr.py --locale ko_kr
python -B mod/asr/compare_asr.py --locale de_de
~~~

같은 소스 파일과 SRT가 로컬의 test/en_us, test/ko_kr, test/de_de에 존재하면 재채점할 수 있습니다. 테스트 미디어와 가중치는 **개인 파일 및 외부 배포 자료이므로 공개 Git 저장소에 포함하지 않습니다.** 원본 및 결과 미디어를 업로드하지 않았습니다.

## 5. 평가 용어집

| 용어 | 정식 의미 | 주의 |
|---|---|---|
| LID | Language Identification, 언어 감지 | 5/5 표결은 100% 신뢰확률이 아님 |
| RMS | Root Mean Square, 제곱평균제곱근 | 신호 세기 지표이며 음성 여부는 확정할 수 없음 |
| FFT | Fast Fourier Transform, 주파수 성분 분석 | 사전 후보 선정에 사용, ASR 모델과는 별도 |
| Spectrogram | 시간·주파수 시각화 | 현재 전처리는 이미지 생성이 아님 |
| Speech band | 음성 유사 주파수 대역 | 음악·효과음도 포함될 수 있음 |
| LID vote | 복수 구간 언어 토큰 표결 | 예측 개수와 보정된 확률은 다름 |
| Gold / ChatGPT reference | 사람 검수 정답 / ChatGPT 음성입력 자동 전사 | ChatGPT 부분 WER는 정답률이 아닌 상대 비교 |
| ASR | Automatic Speech Recognition, 자동 음성 인식 | 음성에서 단어·문장 인식 |
| STT | Speech-to-Text | ASR 결과의 문자화 기능 |
| WER | Word Error Rate | **(S+D+I)/N**, 단어 단위, 영어 주지표 |
| CER | Character Error Rate | **(S+D+I)/N**, 문자 단위, 한국어 보조지표 |
| S, D, I, N | Substitution(대체), Deletion(누락), Insertion(삽입), 정답 단위 수 | 삽입이 많으면 오류율 100% 초과 가능 |
| Levenshtein distance | 최소 편집거리 | 발화별 오류를 합산 |
| Normalization | Unicode NFKC, 소문자화, 문장부호/기호 제거, 공백 정규화 | 숫자 발음 표준화·고유명사 치환은 미적용 |
| Ground truth | 검증 기준 전사문 | 모델 생성문과 구분 |
| FLEURS | 다국어 음성 평가 데이터셋 | train/dev/test 분할을 혼동하지 않음 |
| Bootstrap 95% CI | 관측 발화를 재추출해 계산한 오류율 불확실성 구간 | 작은 표본, 선택 편향을 완전히 제거하지 못함 |
| RTF | Real-Time Factor = 처리시간/음성 길이 | 낮을수록 빠름 |
| RTFx | 음성 길이/처리시간 = 1/RTF | 높을수록 빠름 |
| Beam search | 여러 텍스트 경로를 평가하는 디코딩 | beam 설정은 속도·정확도 영향 |
| VAD / Chunking | 음성 구간 감지 / 긴 음성 분할 | 입력 분할이 결과에 영향 |
| Forced alignment | 주어진 텍스트를 음성 시간축에 정렬 | 전사 자체가 정확하다는 의미 아님 |
| SRT cue | 자막 번호·시작/종료 시각·텍스트 단위 | 텍스트 WER와 시간 품질을 따로 측정 |
| FP16 / BF16 | GPU 추론 수치 정밀도 | VRAM과 연산의 차이 |
| WER/CER 비교 한계 | 같은 언어·같은 정규화·같은 데이터셋에서 평가 | 서로 다른 단위와 언어는 직접 평균 불가 |

공식 지표 설명: [Hugging Face — Evaluation metrics for ASR](https://huggingface.co/learn/audio-course/en/chapter5/evaluation). 일반적으로 영어처럼 단어 경계가 명확한 언어는 WER를 사용하고, 문자 기준 평가가 더 유효한 언어는 CER를 사용합니다.

## 6. 미완료 검증

- **영어 647개 공식 test 전체 발화 평가 및 다른 데이터셋 교차 검증:** 미완료
- 동일 엔진/배치·디코딩·로딩 조건으로 통제한 순수 추론속도 비교: 미완료
- 장편 실제 영상의 발화 분할·SRT cue 시간 정렬 정확도: 미완료
- 영어/한국어 별도 도메인에 대한 반복실험 및 충분한 표본의 통계적 확증: 미완료

결론은 **“이번 영어 40발화에서 Qwen3-ASR 1.7B가 관측 최저 WER”**이며, 전역적으로 단정할 수 있는 최종 승자라는 표현은 사용하지 않습니다.

---

## 자동 언어 감지 및 모델 선택

기본 엔진은 **auto**입니다. FFmpeg로 오디오를 메모리에 추출하면서 **12초 구간의 RMS(음량)와 FFT 음성 주파수대(120~3,800Hz) 에너지**를 계산합니다. 서로 45초 이상 떨어진 높은 음량 구간 최대 5개에 Whisper large-v3의 언어 감지(LID)를 적용하고 **다수결로 영상 전체의 언어 하나만 선택**합니다. 영상 도중 언어가 바뀌어도 모델을 전환하지 않습니다. 음악·효과음이 큰 경우 감지가 틀릴 수 있습니다. 여러 언어가 나오면 표가 많은 언어 하나를 사용하고, 동률이면 선택된 고음량 구간의 RMS 합계가 큰 언어를 선택하며 경고합니다.

**Whisper large-v3가 식별하는 공식 100개 언어 코드를 모두 처리할 수 있습니다.** 다음 30개 FLEURS 언어·지역 코드 중 실제 측정된 15개는 기존 소규모 벤치마크에서 오류율이 가장 낮았던 실행 방식을 우선 선택하고, **나머지 15개는 Whisper turbo를 대체 경로로 사용**합니다. 나머지 70개 Whisper 언어 코드에도 같은 대체 경로가 적용됩니다.

| 언어 | 코드 | 자동 선택 모델 | 기존 근거 |
|---|---|---|---|
| 영어 | en | Qwen3-ASR 1.7B HF | test40 WER 4.01% |
| 한국어 | ko | BuzzASR Korean beam5 | val7 CER 10.25% |
| 독일어 | de | Granite Speech 470M | val7 WER 5.15% |
| 일본어 | ja | **Whisper large-v3-turbo** | val7 CER **2.39%** |
| 체코어 | cs | Parakeet TDT v3 | val7 WER 14.66% |
| 덴마크어 | da | Parakeet TDT v3 | val7 WER 38.26% |
| 그리스어 | el | Parakeet TDT v3 | val7 WER 31.40% |
| 스페인어 | es | Granite Speech 470M | val7 WER 3.33% |
| 프랑스어 | fr | Granite Speech 2B | val7 WER 3.61% |
| 네덜란드어 | nl | Parakeet TDT v3 | val7 WER 13.51% |
| 폴란드어 | pl | Parakeet TDT v3 | val7 WER 17.24% |
| 포르투갈어 | pt | Whisper large-v3-turbo | val7 WER 8.39% |
| 루마니아어 | ro | Parakeet TDT v3 | val7 WER 33.70% |
| 러시아어 | ru | Parakeet TDT v3 | val7 WER 18.64% |
| 스웨덴어 | sv | Parakeet TDT v3 | val7 WER 20.27% |
| 아랍어 | ar | Whisper large-v3-turbo | 미측정 |
| 중국어(표준) | zh | Whisper large-v3-turbo | 미측정 |
| 광둥어 | yue | Whisper large-v3-turbo | 미측정 |
| 페르시아어 | fa | Whisper large-v3-turbo | 미측정 |
| 필리핀어 | tl | Whisper large-v3-turbo | 미측정 |
| 핀란드어 | fi | Whisper large-v3-turbo | 미측정 |
| 힌디어 | hi | Whisper large-v3-turbo | 미측정 |
| 헝가리어 | hu | Whisper large-v3-turbo | 미측정 |
| 인도네시아어 | id | Whisper large-v3-turbo | 미측정 |
| 이탈리아어 | it | Whisper large-v3-turbo | 미측정 |
| 마케도니아어 | mk | Whisper large-v3-turbo | 미측정 |
| 말레이어 | ms | Whisper large-v3-turbo | 미측정 |
| 태국어 | th | Whisper large-v3-turbo | 미측정 |
| 튀르키예어 | tr | Whisper large-v3-turbo | 미측정 |
| 베트남어 | vi | Whisper large-v3-turbo | 미측정 |

**주의:** 기존 성능은 짧은 공식 평가 부분표본에서 얻은 잠정적인 모델 선택 근거이며 언어 전체에서 최고라는 보장은 없습니다. 음악이 사람 음성보다 크면 LID가 틀릴 수 있습니다. 모델 가중치가 없는 경우에는 설치된 Whisper로 전환하며 다운로드하지 않습니다. 비-Whisper 선택 모델의 자막 시간은 약 12초 오디오 구간에 기반한 근사이며 단어 단위 강제 정렬과 다릅니다.

~~~bat
out\asr.bat "video.mp4" --asr-only
out\asr.bat "video.mp4" --probe-only
out\asr.bat "video.mp4" --source-language ja --asr-only
out\asr.bat --list-routing
out\asr_gui.bat
~~~

이전 수동 엔진 선택은 --engine whisper, --engine qwen17, --engine qwen06으로 유지합니다. 자동 선택은 언어별 모델 이름이 포함된 SRT를 입력 영상 옆에 생성하며 기존 자막은 덮어쓰지 않습니다. --probe-only는 언어와 모델만 확인하고 파일을 생성하지 않습니다.

---

## ASR 처리 원리

ASR(Automatic Speech Recognition)은 음성에서 텍스트를 인식하는 기술입니다. LzASR은 먼저 **언어 감지(LID)**를 수행한 다음 실측 근거에 따라 **해당 언어에 맞는 로컬 ASR 모델 하나**를 선택합니다. **큰 소리 자체가 음성이라는 뜻은 아닙니다.** 음향 분석은 언어 감지에 사용할 표본을 고르는 역할입니다.

~~~mermaid
flowchart TD
    A["영상·음성 파일"] --> B["FFmpeg: 16 kHz 모노 PCM"]
    B --> C["12초 구간 RMS·FFT 분석"]
    C --> D["서로 떨어진 고활동 구간 최대 5개"]
    D --> E["Whisper large-v3 언어 감지"]
    E --> F["언어 다수결 / 동률 시 RMS 합계"]
    F --> G["언어별 모델 라우팅"]
    G --> H{"선택 모델 설치?"}
    H -->|예| I["선택 모델로 전체 ASR"]
    H -->|아니오| J["Whisper turbo 대체"]
    I --> K["모델명 포함 SRT"]
    J --> K
~~~

### 1. 음량(RMS)과 스펙트럼(FFT)의 차이

| 개념 | 원리 | LzASR에서의 역할 |
|---|---|---|
| 파형(Waveform) | 시간에 따른 음향 진폭 | FFmpeg로 16 kHz 모노 PCM을 메모리에 디코딩 |
| RMS | 진폭의 제곱평균제곱근 | 12초 구간의 평균 신호 세기 계산 |
| FFT | 오디오 파형을 주파수 성분으로 변환 | 120~3,800 Hz 음성 유사 대역 에너지의 비중 추정 |
| Modulation | 소구간별 음량의 시간적 변동 | 발화처럼 강약이 바뀌는 구간에 가점 |
| Spectrogram | 여러 시간 구간의 주파수 스펙트럼을 연결한 표현 | 별도 이미지·파일을 만들지 않음 |
| VAD | 음성이 있는 구간을 검출 | 현재 구현은 학습된 VAD가 아닌 음량·대역 기반 근사 필터 |

수식은 **RMS = sqrt(Σ x[n]² / N)**이며, 값은 dBFS가 아니라 **선형 PCM 진폭**입니다. FFT 대역 비중은 120~3,800 Hz 에너지 합계를 50~7,600 Hz 에너지 합계로 나눈 값입니다. FFT는 각 12초 청크 **중앙 약 1초**에 적용하므로 전체 오디오를 시각화한 스펙트로그램과 다릅니다. Whisper 내부에서 사용하는 **log-Mel 특징 추출**과도 구별해야 합니다.

### 2. 음성 후보 구간을 여러 개 뽑는 이유

전체 오디오를 12초 단위로 읽어 **RMS ≥ 약 0.002**, 음성 유사 주파수 비율 **≥ 0.30**인 구간을 후보로 삼습니다. RMS·대역 비중·0.2초 소구간의 음량 변동성을 결합한 점수가 높은 순서대로 고르되, **최소 45초 이상 떨어진 최대 5개**만 선택합니다. 영상 앞부분이 정적이나 오프닝 음악이더라도 중·후반 구간을 검사할 수 있습니다.

**한계:** 큰 배경음악·박수·효과음도 이 조건을 통과할 수 있습니다. 이 과정은 신경망 기반의 확정적 음성 분리가 아니라 **경량 휴리스틱**입니다. 따라서 스펙트럼만 보고 언어가 무엇인지 맞히는 것은 아닙니다.

### 3. LID가 언어를 결정하는 방법

Whisper large-v3가 각 후보 구간에 대해 언어 토큰을 출력합니다. 설치된 설정에서 읽은 **100개 언어 코드**를 지원하며, **최다 득표 언어**를 영상 전체의 대표 언어로 선택합니다. 동률이면 해당 언어로 분류된 구간의 **RMS 합계**가 큰 쪽을 선택하고 혼합 언어 경고를 출력합니다. **영상 중간에 언어가 바뀌더라도 모델은 전환하지 않습니다.**

다섯 구간 모두 영어라고 판별한 **5/5**는 *표결 일치*이지 **언어 정확도 100% 또는 신뢰확률 100%**가 아닙니다. 발화 후보가 없으면 정상적인 언어 판별이 불가능하므로 오류를 보고해야 합니다.

### 4. 언어마다 다른 ASR 모델을 쓰는 이유

언어의 음운·표기 체계, 모델 학습 분포, 녹음 환경, 억양, 디코딩 방식에 따라 모델 정확도가 달라집니다. 따라서 **같은 언어의 측정값 중 오류율이 가장 낮았던 모델+실행 조건**을 우선합니다.

| 언어 / 범위 | 우선 모델 | 관측한 평가 근거 |
|---|---|---|
| 영어 | Qwen3-ASR 1.7B HF | FLEURS test **40발화**, WER 4.01% |
| 한국어 | BuzzASR Korean beam=5 청크 | validation **7발화**, CER 10.25% |
| 일본어 | **Whisper large-v3-turbo** | validation **7발화**, CER **2.39%** |
| 독일어 | Granite Speech 470M | validation **7발화**, WER 5.15% |
| 그 외 측정된 11개 언어 | 각각 최저 관측 오류율 실행기 | 대부분 validation **7발화** |
| 측정하지 못한 85개 언어 코드 | Whisper turbo 대체 | 자동 감지 가능과 품질 검증은 별도 |

**100개 언어 코드의 LID 경로가 있다고 해서 100개 언어에서 최고 정확도가 검증된 것은 아닙니다.** 설치된 선정 모델이 없으면 자동 다운로드하지 않고 Whisper로 대체합니다. 모델 비교에서는 Whisper/BuzzASR의 시퀀스 생성 계열, Granite 470M의 CTC 계열, Parakeet TDT의 전사 방식뿐 아니라 **beam, 청크 길이, 언어 프롬프트, 실행기**도 함께 구분해야 합니다.

### 5. WER·CER와 자막 타임스탬프는 다릅니다

전사 오류율은 **(S+D+I)/N**으로 계산합니다. S는 대체(Substitution), D는 누락(Deletion), I는 삽입(Insertion), N은 기준 전사의 단위 수입니다. **WER**에서는 단어를 세고 **CER**에서는 문자를 셉니다. 예를 들어 기준 단어 10개 중 대체 1개·누락 1개라면 WER는 **20%**입니다. 삽입이 많으면 오류율이 100%를 넘을 수도 있습니다.

일본어 등은 띄어쓰기만으로 단어 경계를 안정적으로 나누기 어려워 CER를 사용하기도 하며, 본 한국어 비교 역시 CER를 사용했습니다. **WER와 CER, 서로 다른 데이터 분할의 점수는 무작정 평균하거나 직접 순위 비교할 수 없습니다.**

**정확한 전사문**과 **정확한 자막 시각**도 다릅니다. 현재 비-Whisper 자동 경로는 약 **12초 음향 청크 단위**의 근사 시각을 기록합니다. 이는 **단어별 Forced Alignment 검증**과 다르며, Whisper 실행기의 시간 정렬 품질 역시 별도로 검증해야 합니다.

### 6. 검수 정답(Gold)과 ChatGPT reference

**사람이 교정한 Gold Reference**는 실제 음성을 듣고 독립적으로 검토·교정한 정답 전사입니다. **ChatGPT reference**는 ChatGPT 앱의 음성 입력 기능으로 음성을 직접 받아쓰기한 자동 전사이며, 사람이 교정한 정답이 아닙니다.

**Reference를 생성하는 단계**에서는 FFmpeg로 오디오를 추출·형식 변환하고, **ChatGPT 자체 음성 입력의 반환 텍스트만 참조**합니다. Whisper, Qwen 또는 다른 로컬 ASR의 출력으로 ChatGPT reference를 만들거나 빈 내용을 보완하지 않습니다. 로컬 모델은 이후 비교 대상일 뿐입니다.

**부분 평가 사례:** 장편 전체 02:37:54 중 00:00:00~00:37:45만 ChatGPT 자동 전사를 확보했습니다(5개 구간, 정규화 2,656단어). 9개 모델의 편집거리를 대응 시간 창으로 합산했으므로 새 WER는 전체 영상 점수도 절대 인식 정확도도 아닙니다. 00:37:45 이후 구간은 음성 입력이 빈 값을 반환하여 미완료입니다.

**타임스탬프:** 청크 경계에 적힌 SRT 시작·종료 시각은 개별 문장/단어의 실제 발화 시점이 아닙니다. 문장별 정확한 타임스탬프와 참조 전사의 누락률은 추가 검증이 필요합니다.

**오디오 추출:** 영상의 오디오 트랙을 추출하는 것과 음악·효과음을 제거하고 보컬만 분리하는 것은 다릅니다. 현재는 전체 오디오 트랙 추출만 검증했으며 보컬 분리는 미완료입니다.

### 7. 실제 처리와 미검증 범위

- **언어 감지**는 원본 오디오를 메모리에서 읽어 처리하며 별도 WAV·스펙트럼·JSON 파일은 생성하지 않습니다.
- **전체 전사**에서는 조용한 말을 놓치지 않도록 구간 통과 문턱값을 약 **RMS 0.00020**으로 낮추어 사용합니다. 고음량 후보 선정 문턱값 약 0.002와 구분합니다.
- 입력 원본과 기존 자막을 보존하고 새 자막은 **모델명이 포함된 SRT**로 기록합니다.
- 언어 선택과 일부 실모델 GPU 전사는 검증했으나 **100개 언어의 전체 실영상 E2E·단어별 시각 정확도**는 검증되지 않았습니다.

**공식 이론·자료:** [Whisper 모델 카드](https://github.com/openai/whisper/blob/main/model-card.md) · [Whisper large-v3](https://huggingface.co/openai/whisper-large-v3) · [Google FLEURS](https://huggingface.co/datasets/google/fleurs) · [ASR 평가 지표 WER/CER](https://huggingface.co/learn/audio-course/chapter5/evaluation) · [FFmpeg](https://ffmpeg.org/ffmpeg.html)
