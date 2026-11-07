# LzASR — Automatic Speech Recognition (ASR)

**Public baseline 0.0.0**

Local audio/video speech recognition with model-named SRT output and official speech-recognition reference comparisons.

![ASR model comparison: English WER, Korean CER, German WER, observed runtime](https://raw.githubusercontent.com/spark00000/LzASR/main/doc/ASR_Integrated_Comparison.svg?sanitize=true)

## 1. 영어 (WER)

FLEURS en_us **test**, 40 independent utterances / 897 reference words, 424.02 seconds of audio.
The lowest **observed** word error rate was **4.01%**, obtained with Qwen3-ASR 1.7B HF native. This is not the full published test-set result.

## 2. 한국어 (CER)

FLEURS ko_kr **validation**, 7 concatenated utterances; BuzzASR Korean (beam=5) measured **10.25% CER** on this small sample.

## 3. 독일어 (WER)

FLEURS de_de **validation**, 7 concatenated utterances; Granite Speech 5.0 2B and Granite Speech 5.0 470M TurboCTC measured **5.15% WER** each on this small sample.

The three languages are listed in their display order. Their test partitions, sizes, and decoding conditions differ: **do not average scores across languages or mix WER with CER**. Audio-to-text accuracy is also distinct from subtitle timestamp accuracy.


## 4. 전체 언어별 실측과 장편 오디오 교차검증

- 기존 공식 평가: **15개 언어에서 61건의 모델/디코더 실측값**. 30개 언어 기준 자료 중 결과 없는 언어는 미측정으로 표시합니다.
- 실제 사용 장편 영상: **약 157.91분 / 30초 구간 316개**, Qwen3-ASR 1.7B HF로 생성한 **자동 Silver 전사 기준**을 사용하고 8개 다른 엔진의 상대 오류율을 비교했습니다.
- 상대 Silver WER: Parakeet v3 **19.42%**, Granite 470M **20.86%**, Whisper turbo **23.56%**, Whisper large-v3 **23.60%**, Granite 2B **26.29%**, Nemotron **35.07%**, Qwen 1.7B 기존 실행기 **39.62%**, Qwen 0.6B **47.24%**.
- **절대 정확도나 최종 모델 순위가 아닙니다.** 자동 전사는 사람이 교정한 Ground Truth가 아니므로 상대 텍스트 일치율만 측정했습니다. 여러 모델이 크게 다른 구간은 향후 음성 청취로 검수해야 합니다.
- 비공개 원본 영상, 파일 이름, 경로, 대사, 원본 자동 전사 SRT는 외부에 전송하지 않습니다. 공개 자료는 집계한 수치와 평가 방법만 포함합니다.

[전체 15개 언어·15개 실행 방식 표와 Silver 상대 비교](ASR-Model-Comparison)

## 5. 자동 언어 감지·모델 선택

모델을 수동 지정하지 않으면 오디오의 **RMS 음량·FFT 음성대역을 이용한 고음량 최대 5구간**에 Whisper 언어 감지를 적용합니다. **100개 언어 ID** 전체를 지원하며, 실측 근거가 있는 15개는 기존 평가의 최저 오류율 실행기를 선택하고 나머지 85개는 Whisper turbo로 대체합니다. **일본어는 Whisper turbo**를 우선 적용합니다.

영상 내 언어가 바뀌어도 하나의 언어·모델만 선택하며, 별도 오디오/스펙트럼 파일은 만들지 않습니다. 모델 변경 없이 결과 SRT만 기존 파일 옆에 생성합니다. [30개 공식 평가 언어별 자동 경로와 사용법](ASR-Model-Comparison#자동-언어-감지-및-모델-선택)

## 6. ASR 처리 이론

~~~mermaid
flowchart TD
    A["FFmpeg 오디오 추출"] --> B["RMS 음량·FFT 대역 분석"]
    B --> C["언어 감지 후보 최대 5개"]
    C --> D["Whisper LID 투표"]
    D --> E["대표 언어 하나 결정"]
    E --> F["언어별 ASR 모델 선택"]
    F --> G["전체 전사·SRT 생성"]
~~~

**RMS는 음량**, **FFT는 주파수 성분**을 측정합니다. 큰 소리가 반드시 사람의 말은 아니므로 별도의 Whisper LID에서 실제 언어를 판별합니다. 영상 중 언어 전환은 추적하지 않으며 하나의 모델로 전체를 처리합니다.

**WER/CER(텍스트 정확도)**, **SRT 타임스탬프 정확도**, **Gold/Silver 정답의 신뢰성**은 서로 다른 평가입니다. 자동 감지 100개 언어 중 실측 근거가 있는 15개 언어에서만 후보 모델을 우선 선정합니다.

[**ASR 이론: RMS·FFT·LID·모델 선택·WER/CER·Gold/Silver**](ASR-Model-Comparison#asr-처리-원리)

## 문서 및 검증 범위

- **[ASR model comparison, SVG, methods and glossary](ASR-Model-Comparison)**
- [Public source](https://github.com/spark00000/LzASR)
- [Baseline 0.0.0](https://github.com/spark00000/LzASR/tree/0.0.0)

Local models, private project files and test recordings are not included in the public repository.

**Qualification: PARTIAL.** Complete official test splits, controlled speed comparisons, fresh-install checks and real-video subtitle timestamp quality remain unverified.
