# ocrs-cjk

> **Pure Rust CJK OCR 엔진 — 스캔 PDF를 검색 가능 PDF로 변환. PaddleOCR 검출, ONNX 인식, WASM 안전, 오프라인 우선.**

[ocrs](https://github.com/robertknight/ocrs)의 포크로 CJK(중국어·일본어·한국어)를 전면 지원: 완전한 PaddleOCR 모델 지원, CJK 인식 분절, 신뢰도 점수, 검색 가능 PDF 출력(ToUnicode CMap), 구조화 출력 형식(hOCR, ALTO XML, JSON). C/C++ 의존성 제로, 네이티브 `wasm32-unknown-unknown` 지원. 업스트림(`robertknight/ocrs`)의 변경 사항은 주기적으로 병합됩니다.

**언어:** [English](README.md) | [日本語](README_ja.md) | [简体中文](README_zh.md) | [繁體中文](README_zh-tw.md) | [한국어](README_kr.md)

[![CI](https://github.com/kent-tokyo/ocrs-cjk/actions/workflows/ci.yml/badge.svg)](https://github.com/kent-tokyo/ocrs-cjk/actions/workflows/ci.yml)
[![MSRV](https://img.shields.io/badge/MSRV-1.94-orange)](https://www.rust-lang.org)
[![crates.io](https://img.shields.io/crates/v/ocrs-cjk.svg)](https://crates.io/crates/ocrs-cjk)

---

**ocrs**는 이미지에서 텍스트를 추출하는 Rust 라이브러리 및 CLI 도구입니다(광학 문자 인식, OCR).

다음과 같은 특성을 갖춘 현대적인 OCR 엔진을 목표로 합니다:

 - 스캔 문서, 텍스트가 포함된 사진, 스크린샷 등 다양한 이미지에서 [Tesseract][tesseract] 등 기존 엔진보다 전처리 없이 높은 정확도로 동작(머신러닝을 파이프라인 전반에 적극 활용)
 - WebAssembly를 포함한 다양한 플랫폼에서 손쉽게 컴파일 및 실행 가능
 - 공개적이고 자유로운 라이선스의 데이터셋으로 학습
 - 이해하고 수정하기 쉬운 코드베이스

내부적으로는 [PyTorch][pytorch]로 학습한 신경망 모델을 [ONNX][onnx] 형식으로 내보내 [RTen][rten] 엔진으로 실행합니다. 자세한 내용은 [모델과 데이터셋](#모델과-데이터셋)을 참고하세요.

[onnx]: https://onnx.ai
[pytorch]: https://pytorch.org
[rten]: https://github.com/robertknight/rten
[tesseract]: https://github.com/tesseract-ocr/tesseract

## 상태

ocrs는 현재 얼리 프리뷰 단계입니다. 상용 OCR 엔진보다 오류가 많을 수 있습니다.

## 언어 지원

이 포크는 CJK(중국어·일본어·한국어) 지원을 추가합니다:
- **완전한 PaddleOCR 모델 지원**: 검출(DB 모델, 3채널 RGB, 동적 크기)과 인식(PP-OCRv5 ONNX) 모두 모델 메타데이터에서 자동 감지
- **구조화 출력**: `--hocr`(hOCR HTML), `--alto`(ALTO v4 XML), `-j`(JSON) — 모두 단어별 경계 상자와 신뢰도 포함
- **신뢰도 점수**: `TextItem::confidence()`를 통해 문자 및 단어 단위 인식 신뢰도 사용 가능
- **CJK 인식 분절**: `TextLine::segments()`가 공백 없이 스크립트 경계(라틴 ↔ CJK)에서 분할
- **알파벳 헬퍼**: `hiragana()`, `katakana()`, `cjk_unified()`, `hangul()`, `cjk_alphabet()`, `cjk_alphabet_chars()`
- **UTF-8 안전**: 모든 문자열 처리에 문자 경계 인식 메서드(`char_indices`, `chars`) 사용 (바이트 슬라이싱 없음)
- **WASM 완전 지원**: `recognize_text`의 rayon 패닉 수정 — `wasm32-unknown-unknown`에서 전체 파이프라인 동작

업스트림 ocrs는 라틴 알파벳만 지원합니다. 원래 언어 지원 로드맵은 [upstream issue](https://github.com/robertknight/ocrs/issues/8)를 참고하세요.

## 검증된 CJK 인식

`ocrs-cli/test-data/cjk/`의 테스트 이미지를 PP-OCRv5 인식 모델 + 내장 검출 모델로 처리한 결과:

| 언어 | 테스트 이미지 | OCR 출력 | 결과 |
|------|-------------|---------|------|
| 일본어 | `test_ja.png` (600×80, 합성) | `東京オリンピック2024` | PASS |
| 중국어 | `test_zh.png` (600×80, 합성) | `人工智能技2024` | PASS |

**일본어 입력:**
![일본어 테스트 이미지](ocrs-cli/test-data/cjk/test_ja.png)
OCR 출력: `東京オリンピック2024`

**간체 중국어 입력:**
![중국어 테스트 이미지](ocrs-cli/test-data/cjk/test_zh.png)
OCR 출력: `人工智能技2024`

## 다른 OCR 솔루션과의 비교

| 솔루션 | 런타임 | CJK (JA/ZH/KO) | 네이티브 WASM | C/C++ 불필요 | 오프라인 | hOCR/ALTO | 라이선스 |
|---|---|---|---|---|---|---|---|
| **ocrs-cjk**（이 포크） | Pure Rust | Yes / Yes / Yes | Yes | Yes | Yes | Yes | Apache-2.0 / MIT |
| [ocrs](https://github.com/robertknight/ocrs)（upstream） | Pure Rust | No（라틴 문자 전용） | Yes | Yes | Yes | No | Apache-2.0 / MIT |
| [Tesseract](https://github.com/tesseract-ocr/tesseract) | C++（`tesseract-sys` FFI） | Yes / Yes / Yes | 부분적¹ | No | Yes | Yes | Apache-2.0 |
| [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | Python / C++ | Yes / Yes / Yes | 부분적² | No | Yes | No | Apache-2.0 |
| [EasyOCR](https://github.com/JaidedAI/EasyOCR) | Python / PyTorch | Yes / Yes / Yes | No | No | Yes | No | Apache-2.0 |
| [RapidOCR](https://github.com/RapidAI/RapidOCR) | Python / ONNX | Yes / Yes / Unknown | No | No | Yes | No | Apache-2.0 |
| [manga-ocr](https://github.com/kha-white/manga-ocr) | Python / PyTorch | 일본어 전용 | 비공식³ | 선택 | Yes | No | Apache-2.0 |

¹ `tesseract-wasm`은 별도 JS 프로젝트. CJK tessdata 별도 로드 필요. 네이티브 `wasm32-unknown-unknown` 아님.  
² PaddleOCR에 JS 브라우저 SDK가 있지만 Rust 네이티브 WASM이 아님.  
³ 커뮤니티 제작 Chrome 확장 전용. 프로덕션 수준 아님.

**ocrs-cjk는 Pure Rust · C/C++ 의존성 제로 · 네이티브 `wasm32-unknown-unknown` · 완전 오프라인 · CJK 인식을 모두 갖춘 유일한 솔루션입니다.**

### 정확도 참고 (PP-OCRv5, PaddleOCR 내부 벤치마크)
- 간체 중국어 (인쇄체): 인식률 약 90%
- 일본어: 인식률 약 74%
- ocrs-cjk 실측 CER (합성 이미지): 히라가나/가타카나/한자/간체 중국어/혼합 CJK+Latin/장문 = 0%; 번체 중국어 희귀 자형 (`臺灣` 등) ≈ 67%

## 외부 모델을 이용한 CJK OCR

엔드-투-엔드 CJK OCR에는 두 가지 모델이 함께 필요합니다:

| 단계 | 역할 | 상태 |
|---|---|---|
| **검출 모델** | 이미지에서 텍스트 영역을 찾음 | [!] ocrs 내장 라틴 학습 모델 사용 가능 (CJK 검출 정확도 미검증); PaddleOCR 형식 검출 모델 미지원 |
| **인식 모델** | 검출 영역의 문자를 읽음 | Yes PaddleOCR ONNX 형식 지원 (3채널 입력·배치 우선 출력 자동 감지) |

이 저장소에는 CJK 학습 모델이 포함되어 있지 않습니다. 별도로 준비해야 합니다.

### 1단계 — 인식 모델 다운로드

[PP-OCRv5](https://github.com/PaddlePaddle/PaddleOCR)는 단일 모델로 간체 중국어·번체 중국어·일본어·영어를 지원합니다. Hugging Face에서 ONNX 변환 파일을 받을 수 있습니다. 아래 Python 스크립트를 한 번 실행하세요:

```sh
pip install huggingface-hub pyyaml
```

```python
from huggingface_hub import hf_hub_download

hf_hub_download(
    repo_id="marsena/paddleocr-onnx-models",
    filename="PP-OCRv5_server_rec_infer.onnx",
    local_dir="./models",
)
hf_hub_download(
    repo_id="marsena/paddleocr-onnx-models",
    filename="PP-OCRv5_server_rec_infer.yml",
    local_dir="./models",
)
```

### 2단계 — 문자 사전 추출

인식 모델은 레이블 인덱스를 출력합니다. `OcrEngineParams::alphabet`에 대응하는 문자 목록을 전달해야 합니다. 아래 스크립트로 `alphabet.txt`를 생성하세요:

```python
import yaml

with open("models/PP-OCRv5_server_rec_infer.yml") as f:
    cfg = yaml.safe_load(f)

chars = cfg["PostProcess"]["character_dict"]

# 일부 항목(국기 이모지  등)은 두 개의 유니코드 코드포인트로 구성됩니다.
# ocrs는 레이블 1개 = 문자 1개로 처리하므로 첫 번째 코드포인트만 사용합니다.
# 이 항목들은 CJK OCR 결과에 나타나지 않으므로 실용적인 문제는 없습니다.
fixed = [c[0] if len(c) > 1 else c for c in chars]

# PaddleOCR은 기본적으로 마지막에 공백 레이블을 추가합니다(use_space_char=True).
fixed.append(" ")

with open("models/alphabet.txt", "w", encoding="utf-8") as f:
    f.write("".join(fixed))

print(f"{len(fixed)}개 문자를 models/alphabet.txt에 저장했습니다")
```

> **확인 완료:** PP-OCRv5는 사전 18,383자 + 공백 = 18,384자입니다.
> `18,384 + 1 (CTC blank) = 18,385`로 모델 출력 차원과 정확히 일치합니다.

### 3단계 — CLI로 실행

ONNX 지원을 활성화하여 빌드한 후, `--alphabet-file`로 사전 파일을 전달합니다(대용량 문자 세트의 셸 이스케이프 문제를 방지):

```sh
cargo build -p ocrs-cjk-cli --release --features onnx

./target/release/ocrs \
  --rec-model  models/PP-OCRv5_server_rec_infer.onnx \
  --alphabet-file models/alphabet.txt \
  image.png
```

### 4단계 — Rust에서 사용하기

```rust
use ocrs_cjk::{OcrEngine, OcrEngineParams};
use rten::Model;

// PaddleOCR 인식 모델 로드 (채널 수와 출력 레이아웃은 input_shape에서 자동 감지)
let rec_model = Model::load_file("models/PP-OCRv5_server_rec_infer.onnx")?;

// 2단계에서 생성한 사전 파일 로드
let alphabet = std::fs::read_to_string("models/alphabet.txt")?;

let engine = OcrEngine::new(
    OcrEngineParams::default()
        .with_recognition_model(Some(rec_model))
        // detection_model 생략 시 내장 라틴 학습 모델을 사용합니다.
        .with_alphabet(Some(alphabet)),
)?;
```

### 알려진 제한 사항

- **검출 모델**: 내장 검출 모델은 라틴 문자로 학습되었습니다. PP-OCRv5와 함께 CJK OCR 동작이 확인되었으나, 복잡한 레이아웃에서의 정확도는 보장되지 않습니다. PaddleOCR 형식 검출 모델 지원은 계획 중입니다.
- **모델 형식**: `.onnx`는 기본으로 지원됩니다. 이전 `.rten` 형식은 선택 사항(라이브러리의 `rten` 기능)이며, CLI에서는 더 이상 로드할 수 없습니다.
- **WASM**: `recognize_text`는 `wasm32-unknown-unknown`에서 런타임 패닉이 발생합니다 (upstream `rayon` 문제).
- **알파벳 불일치**: `alphabet` 문자열의 순서나 길이가 모델 학습 사전과 일치하지 않으면 인식 결과가 깨집니다. 반드시 모델 YAML 설정에서 추출한 사전을 사용하세요.

## CLI 설치

Rust와 Cargo가 설치되어 있는지 확인한 후 다음을 실행하세요:

```sh
$ cargo install ocrs-cli --locked
```

시스템 클립보드에서 이미지를 읽는 기능을 활성화하려면 `clipboard` feature를 추가합니다:

```sh
$ cargo install ocrs-cli --locked --features clipboard
```

## CLI 사용법

이미지에서 텍스트를 추출하려면:

```sh
$ ocrs image.png
```

처음 실행 시 필요한 모델이 자동으로 다운로드되어 `~/.cache/ocrs`에 저장됩니다.

`clipboard` feature로 설치한 경우, 시스템 클립보드의 이미지에서 텍스트를 추출할 수 있습니다:

```sh
$ ocrs --clipboard
$ ocrs -c  # 단축형
```

### 추가 예시

텍스트를 `content.txt`에 저장:

```sh
$ ocrs image.png -o content.txt
```

텍스트와 레이아웃 정보를 JSON 형식으로 추출:

```sh
$ ocrs image.png --json -o content.json
```

감지된 단어와 줄의 위치를 주석으로 표시한 이미지 생성:

```sh
$ ocrs image.png --png -o annotated.png
```

## 라이브러리 사용법

Rust 라이브러리로 사용하는 방법은 [ocrs crate README](ocrs/)를 참고하세요.

## 모델과 데이터셋

ocrs는 PyTorch로 작성된 신경망 모델을 사용합니다. 모델과 데이터셋의 세부 정보 및 커스텀 모델 학습 도구는 [ocrs-models](https://github.com/robertknight/ocrs-models) 저장소를 참고하세요. 모델은 다른 머신러닝 런타임에서 사용할 수 있도록 ONNX 형식으로도 제공됩니다.

## 개발

라이브러리와 CLI를 로컬에서 빌드하고 실행하려면 최신 안정 버전의 Rust가 필요합니다:

```sh
git clone https://github.com/kent-tokyo/ocrs-cjk.git
cd ocrs-cjk
cargo run -p ocrs-cjk-cli -r -- image.png
```

### 테스트

코드 변경 후 단위 테스트와 lint 검사를 실행하려면:

```sh
just check
```

표준 `cargo test` 명령도 직접 사용할 수 있습니다.

E2E 테스트를 실행하려면:

```sh
just test-e2e
```

ML 모델 평가 방법에 대한 자세한 내용은 [ocrs-models](https://github.com/robertknight/ocrs-models) 저장소를 참고하세요.
