# 오디오 CAPTCHA 잡음 설계와 음성인식 공격 실험

숫자 6자리 오디오 CAPTCHA에 9종의 잡음을 여러 SNR로 섞은 뒤, Whisper large-v3 기반 공격자 7종과 오디오 언어 모델 공격자 1종의 공격 성공률과 객관적 명료도(STOI·ESTOI)를 비교한 실험의 코드와 결과입니다.

<!-- 논문 제목과 서지 정보가 정해지면 여기에 적어 주세요. -->

## 구성

| 경로 | 내용 |
|---|---|
| `00_digit_bank.ipynb` | edge-tts로 숫자 음성 60개(목소리 6개 × zero~nine) 합성 |
| `01_main_experiment.ipynb` | 본실험: CAPTCHA 생성 → 잡음 혼합 → 공격자 A1~A8 해독 → STOI·ESTOI → 논문의 표와 그림 |
| `02_main_separation.ipynb` | SepFormer 2화자·3화자 음성 분리 (A4·A5, A7·A8 공격자용) |
| `data/digits/normal/` | 실험에 실제로 사용한 숫자 음성 60개 |
| `runs/main/` | 본실험 결과 (조건당 200개) |

## 공격자와 잡음 이름

| 코드 | 논문 | 설정 | 적용 범위 |
|---|---|---|---|
| `base` | A1 기본 | 온도 0, 재시도 없음, 비음성 판정 기본값 | 전체 |
| `hintX` | A2 디코딩 조정 | 온도 폴백(0~1.0), 비음성 판정 끔 | -20~5dB |
| `hintO` | A3 디코딩 조정 + 프롬프트 | A2 + 'six random digits'를 알려 주는 초기 프롬프트 | -20~5dB |
| `sep_base` | A4 분리 | 2화자 음성 분리 후 두 출력에 A1 적용 | 경쟁 화자 1·2·4명, 다화자 잡음 / -20~5dB |
| `sep_hintX` | A5 분리 + 디코딩 조정 | 2화자 음성 분리 후 두 출력에 A2 적용 | 경쟁 화자 1·2·4명, 다화자 잡음 / -20~5dB |
| `lalm` | A6 오디오 언어 모델 | Qwen2-Audio-7B-Instruct(4비트 양자화), 일반 전사 지시문, 탐욕 디코딩 | 깨끗한 음성, 대역 제한 잡음을 뺀 6종 / -20~5dB |
| `sep3_base` | A7 3화자 분리 | 3화자 음성 분리 후 세 출력에 A1 적용 | 경쟁 화자 2·4명, 다화자 잡음 / -20~5dB |
| `sep3_hintX` | A8 3화자 분리 + 디코딩 조정 | 3화자 음성 분리 후 세 출력에 A2 적용 | 경쟁 화자 2·4명, 다화자 잡음 / -20~5dB |

잡음: `white` 백색 잡음, `ssn` 어음스펙트럼 잡음, `band_low`·`band_mid`·`band_high` 대역 제한 잡음(저역·중역·고역), `talk1`·`talk2`·`talk4` 경쟁 화자 1·2·4명, `babble8` 다화자 잡음(8명)

## 논문의 표·그림과 결과 파일

모두 `runs/main/results/`에 있으며 `01_main_experiment.ipynb`의 6번 셀들이 만듭니다.

| 논문 | 파일 | 셀 |
|---|---|---|
| 표 3 | `table3_best_attacker_rate.csv` (공격자별 값: `table_rate_by_attacker.csv`) | 6-1 |
| 그림 1 | `fig_final.png` | 6-2 |
| 표 4 | `table4_separation_effect.csv` | 6-3 |
| 표 5, 4.5절 A1 기준 비교 | `table_rq3_estoi_threshold.csv` (A1 기준 값은 노트북 출력) | 6-4 |
| 표 6 | `table6_failure_types_pct.csv` (세부 유형별 개수: `table_failure_types.csv`) | 6-5 |
| 3.4절 클리핑 점검 | 노트북 출력 | 6-6 |
| 4.6절 A6와 Whisper 비교 | `table_model_comparison.csv` | 6-7 |
| 3.5절 A6 지시문 선택 | 노트북 출력 | 3-4 |

그 밖의 파일

- `summary_final.csv`: 조건별 가장 강한 공격자, 공격 성공률과 95% 신뢰구간(Wilson), 평균 STOI·ESTOI
- `asr_<공격자>.csv`: 클립별 출력 (`raw` 음성인식 모델의 출력 문자열, `hyp` 출력에서 추출한 숫자열, `first6` 앞 6자리 일치 = 공격 성공, `exact` 완전 일치 채점 기준의 정답 여부)
- `intelligibility.csv`: 클립별 STOI·ESTOI
- `asr_sep*.csv`의 `either`: 분리된 출력 중 하나라도 정답인 비율(공격 성공률의 상한)
- `runs/main/clean.csv`, `mixed.csv`, `separated.csv`, `separated3.csv`: CAPTCHA 정답과 목소리, 잡음 혼합 음성 목록(최대 진폭 `peak` 포함), 2화자·3화자 음성 분리 결과 목록

## 결과만 다시 만들기 (GPU 불필요)

```bash
pip install numpy pandas matplotlib soundfile tqdm
```

`01_main_experiment.ipynb`에서 **0번 셀과 6번 셀들만** 실행하면 위의 표와 그림이 다시 만들어집니다.

## 처음부터 다시 실행하기

### 환경

Windows 11, NVIDIA GPU(8GB), Python 3.11에서 실행했습니다. 디스크 여유 공간이 약 10GB 필요합니다.

### 설치

```bash
pip install -r requirements.txt
# PyTorch와 torchaudio는 CUDA 버전에 맞게 https://pytorch.org 에서 설치 (실험: 2.10.0 nightly, CUDA 12.8)
pip install --no-deps speechbrain==1.1.2   # 설치한 PyTorch를 덮어쓰지 않도록 --no-deps
```

### 데이터 준비

1. MUSAN([OpenSLR 17](https://www.openslr.org/17/))을 내려받아 `speech` 폴더를 `data/noise/musan/speech/`에 둡니다(wav 426개).
2. Whisper large-v3, Qwen2-Audio-7B-Instruct, SepFormer(`speechbrain/sepformer-whamr16k`, `speechbrain/sepformer-wsj03mix`)는 처음 실행할 때 자동으로 내려받습니다.

### 실행 순서

자세한 내용은 `01_main_experiment.ipynb` 맨 위의 안내를 참고하세요.

1. (선택) `00_digit_bank.ipynb`: 숫자 음성이 이미 들어 있으므로 다시 실행하지 않아도 됩니다.
2. `01_main_experiment.ipynb`: 0 → 1 → 2 → 3-1 → 3-2 → 3-3 → 5 (Whisper 공격자 A1~A3, 명료도)
3. `01_main_experiment.ipynb`: 3-4 → 3-5 (오디오 언어 모델 A6)
4. 커널을 끄고 `02_main_separation.ipynb` 실행 (2화자·3화자 음성 분리)
5. 커널을 끄고 `01_main_experiment.ipynb`에서 0 → 3-1 → 3-2 → 4 → 4-2 (A4·A5, A7·A8) → 6 순서로 실행

0번 셀에서 `DRY_RUN = True`로 바꾸면 조건당 5개로 전체 과정을 빠르게 시험해 볼 수 있습니다.

## 재현성

- 무작위 과정은 시드 42로 고정했습니다. 다만 GPU와 라이브러리 버전에 따라 출력이 조금 달라질 수 있습니다.
- edge-tts(Microsoft Edge 온라인 TTS)는 같은 음성이 다시 만들어진다는 보장이 없어서, 실험에 쓴 숫자 음성 60개를 저장소에 포함했습니다.
- 실험 중 생성되는 WAV(깨끗한 음성, 잡음 혼합 음성, 분리된 음성)와 외부 데이터·모델은 용량 때문에 포함하지 않았습니다. 외부 데이터와 모델은 각 출처의 라이선스를 따릅니다.
- 실제 서비스 중인 CAPTCHA는 대상으로 삼지 않았습니다.
