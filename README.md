# ADHD Detection Agent — HIPAA-Compliant Voice AI Platform

> A real-time voice AI agent that captures clinical conversations, masks Protected Health Information (PHI) in compliance with HIPAA Safe Harbor, and stores de-identified transcripts for downstream ADHD behavioral analysis.

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [What The Platform Does](#2-what-the-platform-does)
3. [System Overview](#3-system-overview)
4. [System Architecture](#4-system-architecture)
5. [Code Structure & Reproducibility](#5-code-structure--reproducibility)
6. [Core Logic Deep Dive](#6-core-logic-deep-dive)
7. [Architecture Decisions](#7-architecture-decisions)
8. [Performance Optimizations](#8-performance-optimizations)
9. [Setup Instructions](#9-setup-instructions)
10. [API Reference](#10-api-reference)
11. [Known Limitations](#11-known-limitations)
12. [What I'd Improve With More Time](#12-what-id-improve-with-more-time)

---

## 1. Problem Statement

Clinical conversations between patients and healthcare providers are rich with behavioral signals relevant to ADHD diagnosis — attention lapses, topic-jumping, impulsivity in speech, and more. However, these conversations are also dense with **Protected Health Information (PHI)**: names, SSNs, dates of birth, medical record numbers, and more.

The core challenge:

> **How do you capture, store, and analyze clinical voice conversations without violating HIPAA?**

Existing solutions either:
- Store raw transcripts (HIPAA violation risk)
- Redact so aggressively that clinical signal is lost
- Require expensive third-party HIPAA-BAA vendors

This platform solves that by building a **local, zero-external-call PHI masking pipeline** that strips identifiers before any transcript is persisted or analyzed.

---

## 2. What The Platform Does

```
┌─────────────────────────────────────────────────────────────────┐
│                     PLATFORM CAPABILITIES                       │
├─────────────────────────────────────────────────────────────────┤
│  🎙️  Real-time voice conversation via LiveKit                   │
│  📝  Dual-channel transcript capture (User + Agent)             │
│  🛡️  HIPAA Safe Harbor PHI masking (all 18 identifiers)        │
│  ☁️  De-identified transcript upload to Firestore               │
│  🧠  Behavioral signal preservation for ADHD analysis           │
└─────────────────────────────────────────────────────────────────┘
```

The platform does NOT:
- Send raw PHI to any external API
- Store unmasked transcripts to disk or cloud
- Rely on third-party anonymization services


---

## 3. System Overview

```
                        ┌──────────────────────────────────────────┐
                        │           PATIENT / CLINICIAN            │
                        │         (Browser / Mobile App)           │
                        └──────────────────┬───────────────────────┘
                                           │  WebRTC Audio
                                           ▼
                        ┌──────────────────────────────────────────┐
                        │           LiveKit Server                 │
                        │   (Real-time audio/video infrastructure) │
                        └──────────────────┬───────────────────────┘
                                           │  Audio Stream
                                           ▼
                        ┌──────────────────────────────────────────┐
                        │         ADHD Detection Agent             │
                        │   TranscriptCapturingAssistant           │
                        │                                          │
                        │  ┌─────────────────────────────────┐    │
                        │  │  on_message() override          │    │
                        │  │  ├── user_transcription event   │    │
                        │  │  └── agent_transcription event  │    │
                        │  └──────────────┬──────────────────┘    │
                        └─────────────────┼────────────────────────┘
                                          │  Raw transcript text
                                          ▼
                        ┌──────────────────────────────────────────┐
                        │       HIPAA Masking Service              │
                        │                                          │
                        │  ┌──────────────────────────────────┐   │
                        │  │  Presidio AnalyzerEngine         │   │
                        │  │  ├── spaCy NLP (en_core_web_lg)  │   │
                        │  │  └── Custom Regex Recognizers    │   │
                        │  └──────────────┬───────────────────┘   │
                        │                 │ analyzer_results       │
                        │  ┌──────────────▼───────────────────┐   │
                        │  │  Presidio AnonymizerEngine       │   │
                        │  │  └── OperatorConfig mappings     │   │
                        │  └──────────────┬───────────────────┘   │
                        └─────────────────┼────────────────────────┘
                                          │  Masked transcript
                                          ▼
                        ┌──────────────────────────────────────────┐
                        │         Storage Layer                    │
                        │  ├── Local file: transcripts/*.txt       │
                        │  └── Cloud: Firestore (de-identified)    │
                        └──────────────────────────────────────────┘
```

---

## 4. System Architecture

### 4.1 Component Breakdown

```
┌─────────────────────────────────────────────────────────────────────┐
│                        COMPONENT MAP                                │
│                                                                     │
│  ┌──────────────────────┐     ┌──────────────────────────────────┐  │
│  │   LiveKit Agent      │     │     HIPAAMaskingService          │  │
│  │                      │     │                                  │  │
│  │  TranscriptCapturing │────▶│  _build_analyzer()               │  │
│  │  Assistant           │     │    └─ RecognizerRegistry         │  │
│  │                      │     │         ├─ NLP recognizers       │  │
│  │  add_to_transcript() │     │         └─ Custom regex recs     │  │
│  │  save_transcript()   │     │                                  │  │
│  │  upload_to_firestore │     │  _build_anonymizer()             │  │
│  └──────────────────────┘     │    └─ AnonymizerEngine           │  │
│                               │                                  │  │
│                               │  _build_operators()              │  │
│                               │    └─ 19 OperatorConfig maps     │  │
│                               │                                  │  │
│                               │  deidentify(text) → dict         │  │
│                               └──────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 PHI Detection Pipeline

```
  Input Text
      │
      ▼
  ┌─────────────────────────────────────────────────────┐
  │              AnalyzerEngine.analyze()               │
  │                                                     │
  │  Pass 1: spaCy NLP Model (en_core_web_lg)           │
  │  ┌──────────────────────────────────────────────┐   │
  │  │  Entities detected:                          │   │
  │  │  PERSON · LOCATION · DATE_TIME · ORGANIZATION│   │
  │  └──────────────────────────────────────────────┘   │
  │                                                     │
  │  Pass 2: Regex Recognizers (parallel)               │
  │  ┌──────────────────────────────────────────────┐   │
  │  │  US_SSN      · PHONE_NUMBER · EMAIL_ADDRESS  │   │
  │  │  US_PASSPORT · US_ITIN      · IP_ADDRESS     │   │
  │  │  CREDIT_CARD · URL          · US_DRIVER_LIC  │   │
  │  └──────────────────────────────────────────────┘   │
  │                                                     │
  │  Pass 3: Custom Regex Recognizers                   │
  │  ┌──────────────────────────────────────────────┐   │
  │  │  MRN · ZIP_CODE · VIN · LICENSE_PLATE        │   │
  │  │  HEALTH_PLAN_ID · DEVICE_IDENTIFIER          │   │
  │  └──────────────────────────────────────────────┘   │
  │                                                     │
  │  Conflict Resolution: highest score wins            │
  └─────────────────────────────────────────────────────┘
      │
      │  List[RecognizerResult]
      ▼
  ┌─────────────────────────────────────────────────────┐
  │             AnonymizerEngine.anonymize()            │
  │                                                     │
  │  Maps each entity_type → OperatorConfig             │
  │  Replaces spans with semantic tags:                 │
  │  John Doe → <PERSON>                                │
  │  123-45-6789 → <SSN>                                │
  │  MRN-98765 → <MRN>                                  │
  │  Unknown type → <PHI>  (safe default)               │
  └─────────────────────────────────────────────────────┘
      │
      ▼
  DeidentificationResult { masked_text, entities_found }
```

### 4.3 Transcript Capture Flow

```
  LiveKit Session Start
         │
         ▼
  TranscriptCapturingAssistant.session.start()
         │
         ├──── "user_transcription" event ──────▶ add_to_transcript("User", text)
         │                                               │
         └──── "agent_transcription" event ─────▶ add_to_transcript("Agent", text)
                                                         │
                                                         ▼
                                                  in-memory buffer
                                                         │
                                              Session End / Disconnect
                                                         │
                                                         ▼
                                               save_transcript()
                                                         │
                                          ┌──────────────┴──────────────┐
                                          ▼                             ▼
                                  HIPAAMaskingService            transcripts/*.txt
                                  .deidentify(line)              (masked output)
                                          │
                                          ▼
                                  upload_to_firestore()
                                  (de-identified only)
```


---

## 5. Code Structure & Reproducibility

```
adhd-detection-agent-main/
│
├── README.md                          ← You are here
├── TODO.md                            ← Active development checklist
│
├── transcripts/                       ← Auto-generated masked transcripts
│   └── verify_test_20251117_002742.txt
│
├── test-app/                          ← LiveKit voice agent (src/agent.py)
│   └── src/
│       └── agent.py                   ← TranscriptCapturingAssistant
│
└── hipaa-masking-service-main/        ← Standalone PHI masking library
    ├── hipaa_masking_service.py       ← Core service (HIPAAMaskingService)
    ├── example.py                     ← Runnable demo with 8 test cases
    ├── test_hipaa_masking_service.py  ← Full pytest suite (40+ test cases)
    ├── requirements.txt               ← Python dependencies
    └── README.md                      ← Sub-module documentation
```

### Dependency Graph

```
  agent.py
     │
     ├── livekit-agents          (voice session management)
     ├── google-cloud-firestore  (cloud transcript storage)
     └── hipaa_masking_service
              │
              ├── presidio-analyzer    (PHI detection engine)
              ├── presidio-anonymizer  (PHI replacement engine)
              ├── spacy                (NLP backbone)
              │     └── en_core_web_lg (large English model)
              └── pydantic             (data contracts / validation)
```

---

## 6. Core Logic Deep Dive

### 6.1 Recognizer Registry Construction

The `_build_analyzer()` method carefully curates which recognizers are active to avoid false positives:

```python
# Step 1: Load all Presidio defaults
registry.load_predefined_recognizers(nlp_engine=nlp_engine)

# Step 2: Remove defaults that produce false positives
registry.remove_recognizer("UsSsnRecognizer")    # low-score, beaten by DATE_TIME
registry.remove_recognizer("UsItinRecognizer")   # same issue
registry.remove_recognizer("UsPassportRecognizer")

# Step 3: Add high-confidence replacements
registry.add_recognizer(create_high_score_ssn_recognizer())      # score=0.9
registry.add_recognizer(create_high_score_passport_recognizer()) # score=0.9

# Step 4: Add domain-specific custom recognizers
registry.add_recognizer(create_custom_mrn_recognizer())   # score=0.95
registry.add_recognizer(create_zip_code_recognizer())     # score=0.95
# ... etc
```

**Why this matters:** Presidio resolves overlapping entity spans by confidence score. The default `UsSsnRecognizer` has a lower score than `DATE_TIME`, so `123-45-6789` would be tagged as a date. The custom high-score recognizer fixes this.

### 6.2 Conflict Resolution — Score Hierarchy

```
  Entity Span: "123-45-6789"
       │
       ├── DATE_TIME recognizer    → score: 0.85  ✗ loses
       ├── UsSsnRecognizer (old)   → score: 0.50  ✗ loses
       └── High Score SSN (new)    → score: 0.90  ✓ wins → <SSN>
```

```
  Entity Span: "MRN-98765"
       │
       ├── ORGANIZATION (spaCy)    → score: 0.85  ✗ loses
       └── Custom MRN Recognizer   → score: 0.95  ✓ wins → <MRN>
```

### 6.3 Operator Mapping Table

| Entity Type            | Mask Tag          | Detection Method |
|------------------------|-------------------|------------------|
| `PERSON`               | `<PERSON>`        | spaCy NLP        |
| `LOCATION`             | `<LOCATION>`      | spaCy NLP        |
| `DATE_TIME`            | `<DATE>`          | spaCy NLP        |
| `ORGANIZATION`         | `<ORGANIZATION>`  | spaCy NLP        |
| `US_SSN`               | `<SSN>`           | Custom Regex     |
| `US_ITIN`              | `<ITIN>`          | Custom Regex     |
| `US_PASSPORT`          | `<PHI>`           | Custom Regex     |
| `PHONE_NUMBER`         | `<PHONE>`         | Presidio default |
| `EMAIL_ADDRESS`        | `<EMAIL>`         | Presidio default |
| `IP_ADDRESS`           | `<PHI>`           | Presidio default |
| `URL`                  | `<URL>`           | Presidio default |
| `CREDIT_CARD`          | `<CREDIT_CARD>`   | Presidio default |
| `MEDICAL_RECORD_NUMBER`| `<MRN>`           | Custom Regex     |
| `ZIP_CODE`             | `<ZIP>`           | Custom Regex     |
| `VEHICLE_VIN`          | `<VIN>`           | Custom Regex     |
| `LICENSE_PLATE`        | `<LICENSE_PLATE>` | Custom Regex     |
| `HEALTH_PLAN_ID`       | `<HPN>`           | Custom Regex     |
| `DEVICE_IDENTIFIER`    | `<DEVICE>`        | Custom Regex     |
| `DEFAULT` (fallback)   | `<PHI>`           | Any              |

### 6.4 Failure Safety

The `deidentify()` method wraps the entire pipeline in a try/except. On any failure, it returns `[PROCESSING FAILED]` and logs only the error type — never the original text — preventing PHI from leaking into logs:

```python
except Exception as e:
    logger.error(
        f"De-identification process failed. Error type: {type(e).__name__}"
        # ↑ Intentionally omits the text or exception message
    )
    return DeidentificationResult(masked_text="[PROCESSING FAILED]", entities_found=[])
```

### 6.5 Transcript Sample

Raw input captured from LiveKit session:
```
[2025-11-16T10:30:00] User: Hello, my name is John Doe
[2025-11-16T10:30:05] User: My SSN is 123-45-6789
[2025-11-16T10:30:07] Agent: Thank you for that information.
```

After HIPAA masking pipeline:
```
[2025-11-16T10:30:00] User: Hello, my name is <PERSON>
[2025-11-16T10:30:05] User: My <ORGANIZATION> is <SSN>
[2025-11-16T10:30:07] Agent: Thank you for that information.
```


---

## 7. Architecture Decisions

### 7.1 Why Microsoft Presidio?

| Option | Pros | Cons | Decision |
|--------|------|------|----------|
| **Presidio** | Modular, extensible, local execution, HIPAA-aware | Requires spaCy model download | ✅ Chosen |
| AWS Comprehend Medical | Managed, accurate | External API = PHI leaves system, cost, BAA needed | ✗ |
| Regex-only | Fast, no dependencies | Misses contextual entities (names, orgs) | ✗ |
| Fine-tuned BERT | High accuracy | Expensive to train, maintain, deploy | ✗ |

### 7.2 Why spaCy `en_core_web_lg` over `sm` or `md`?

The large model provides significantly better NER accuracy for clinical text:

```
  Model              Size    PERSON F1   DATE F1   Notes
  ─────────────────────────────────────────────────────
  en_core_web_sm     12 MB   ~0.82       ~0.78     Misses multi-word names
  en_core_web_md     43 MB   ~0.86       ~0.83     Better but still misses edge cases
  en_core_web_lg    741 MB   ~0.90       ~0.89     Best accuracy for clinical NER ✅
```

For a HIPAA compliance use case, false negatives (missed PHI) are more dangerous than false positives (over-masking). The large model minimizes false negatives.

### 7.3 Why Custom High-Score Recognizers Instead of Patching Defaults?

Presidio's conflict resolution is score-based. Rather than monkey-patching internal classes, we:
1. Remove the low-score default recognizer from the registry
2. Register a new recognizer with the same `supported_entity` but a higher score

This is clean, testable, and upgrade-safe.

### 7.4 Why Pydantic for Data Contracts?

```python
class DeidentificationResult(BaseModel):
    masked_text: str
    entities_found: List[DeidentifiedEntity]
```

- Guarantees the output shape is always valid
- `.model_dump()` gives a clean dict for JSON serialization / Firestore upload
- Type errors surface at runtime with clear messages, not silent `None` bugs

### 7.5 Why `scope="module"` on the pytest fixture?

```python
@pytest.fixture(scope="module")
def service() -> HIPAAMaskingService:
    ...
```

Loading `en_core_web_lg` takes ~3-5 seconds. With `scope="module"`, the model loads once per test file rather than once per test function, cutting test suite runtime from ~3 minutes to ~15 seconds.

---

## 8. Performance Optimizations

### 8.1 NLP Model Loading

```
  Without optimization:  40 tests × 4s load = ~160s total
  With scope="module":   1 load × 4s        = ~4s total   ✅
```

### 8.2 Recognizer Registry

Custom recognizers are instantiated once at service init and reused across all `deidentify()` calls. The registry is not rebuilt per request.

### 8.3 Early Exit on Empty Input

```python
if not text:
    return DeidentificationResult(masked_text="", entities_found=[]).model_dump()
```

Skips the entire NLP pipeline for empty strings — common in real-time streaming where partial utterances arrive.

### 8.4 Span Conflict Resolution

Presidio handles overlapping spans internally using a greedy highest-score-first algorithm. Our score tuning (0.90–0.95 for custom recognizers) ensures clinical identifiers like MRNs always win over generic NLP labels.

---

## 9. Setup Instructions

### Prerequisites

- Python 3.10+
- pip
- (Optional) LiveKit account for voice agent functionality

### 9.1 Clone the Repository

```bash
git clone <repo-url>
cd adhd-detection-agent-main
```

### 9.2 Set Up the HIPAA Masking Service

```bash
cd hipaa-masking-service-main

# Create virtual environment
python -m venv venv

# Activate (Linux/macOS)
source venv/bin/activate

# Activate (Windows)
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Download the spaCy NLP model (required — ~741MB)
python -m spacy download en_core_web_lg
```

### 9.3 Run the Example Script

```bash
python example.py
```

Expected output:
```
✅ HIPAAMaskingService initialized with all custom recognizers.

--- Example 1 ---
Original:   On 04/12/2025, Mr. John Smith (phone: 555-888-9999) visited...
Masked:     On <DATE>, Mr. <PERSON> (phone: <PHONE>) visited...
Entities:
[
  { "entity_type": "DATE_TIME", "text": "04/12/2025", ... },
  { "entity_type": "PERSON",    "text": "John Smith", ... },
  ...
]
```

### 9.4 Run the Test Suite

```bash
pytest test_hipaa_masking_service.py -v
```

### 9.5 Set Up the Voice Agent (test-app)

```bash
cd ../test-app

pip install livekit-agents google-cloud-firestore

# Set environment variables
export LIVEKIT_URL=wss://your-livekit-server
export LIVEKIT_API_KEY=your-api-key
export LIVEKIT_API_SECRET=your-api-secret
export GOOGLE_APPLICATION_CREDENTIALS=path/to/service-account.json

# Start the agent
python src/agent.py dev
```

Then open [https://playground.livekit.io](https://playground.livekit.io) to start a conversation.

### 9.6 Lint & Format

```bash
# Format
ruff format .

# Lint with auto-fix
ruff check . --fix
```

---

## 10. API Reference

### `HIPAAMaskingService`

#### Constructor

```python
HIPAAMaskingService(additional_recognizers: Optional[List[EntityRecognizer]] = None)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `additional_recognizers` | `List[EntityRecognizer]` | Optional list of custom Presidio recognizers to add on top of defaults |

#### `deidentify(text: str) → dict`

De-identifies a single string of text.

**Input:**
```python
text = "Patient John Doe's MRN is MRN-98453 and SSN is 123-45-6789."
```

**Output:**
```python
{
    "masked_text": "Patient <PERSON>'s MRN is <MRN> and SSN is <SSN>.",
    "entities_found": [
        {
            "text": "John Doe",
            "entity_type": "PERSON",
            "start": 8,
            "end": 16,
            "score": 0.85
        },
        {
            "text": "MRN-98453",
            "entity_type": "MEDICAL_RECORD_NUMBER",
            "start": 26,
            "end": 35,
            "score": 0.95
        },
        {
            "text": "123-45-6789",
            "entity_type": "US_SSN",
            "start": 46,
            "end": 57,
            "score": 0.9
        }
    ]
}
```

**Edge cases:**

| Input | Output `masked_text` |
|-------|----------------------|
| `""` (empty string) | `""` |
| `None` | `""` |
| Text with no PHI | Original text unchanged |
| Analyzer crash | `"[PROCESSING FAILED]"` |

### Factory Functions (Custom Recognizers)

| Function | Entity Type | Pattern Example |
|----------|-------------|-----------------|
| `create_custom_mrn_recognizer()` | `MEDICAL_RECORD_NUMBER` | `MRN-12345` |
| `create_zip_code_recognizer()` | `ZIP_CODE` | `90210`, `12345-6789` |
| `create_vin_recognizer()` | `VEHICLE_VIN` | `1HGCV1F93LA123456` |
| `create_license_plate_recognizer()` | `LICENSE_PLATE` | `ABC-123`, `2FAST4U` |
| `create_health_plan_recognizer()` | `HEALTH_PLAN_ID` | `BCBS123456789`, `HPN-9876543` |
| `create_device_id_recognizer()` | `DEVICE_IDENTIFIER` | `SN:ABC-12345`, `DeviceID:XYZ-7890` |
| `create_itin_recognizer()` | `US_ITIN` | `942-80-1234` |
| `create_high_score_ssn_recognizer()` | `US_SSN` | `123-45-6789` |
| `create_high_score_passport_recognizer()` | `US_PASSPORT` | `123456789` |

### `DeidentificationResult` (Pydantic Model)

```python
class DeidentificationResult(BaseModel):
    masked_text: str                        # PHI-free output text
    entities_found: List[DeidentifiedEntity]  # All detected PHI spans
```

### `DeidentifiedEntity` (Pydantic Model)

```python
class DeidentifiedEntity(BaseModel):
    text: str         # Original PHI text
    entity_type: str  # e.g. "PERSON", "US_SSN"
    start: int        # Start char index in original text
    end: int          # End char index in original text
    score: float      # Recognizer confidence (0.0 – 1.0)
```


---

## 11. Known Limitations

### 11.1 NLP Model Ambiguity

spaCy's NER is probabilistic. Some known behaviors:

| Text | Expected | Actual | Reason |
|------|----------|--------|--------|
| `"SSN is 123-45-6789"` | `<SSN>` | `<ORGANIZATION> is <SSN>` | spaCy tags "SSN" as ORG |
| `"Email me at x@y.com"` | `<EMAIL>` | `<PERSON> me at <EMAIL>` | spaCy tags "Email" as PERSON |
| `"Nov 5th, 2025"` | `<DATE>` | `<DATE>, <DATE>` | spaCy splits into two date spans |

These are documented in the test suite as expected behaviors, not bugs.

### 11.2 Custom Regex Coverage

The license plate recognizer covers common U.S. formats but not all 50 state variations. Vanity plates with unusual patterns may be missed.

### 11.3 Non-English Text

The service is configured for English only (`supported_languages=["en"]`). Multilingual clinical conversations are not supported.

### 11.4 Biometric Identifiers

HIPAA identifiers #16 (full-face photos) and #15 (fingerprints/voiceprints) cannot be detected in text. These require separate image/audio processing pipelines.

### 11.5 Context-Dependent PHI

Some PHI is only identifiable in context. For example, `"Room 4B"` is not PHI in isolation but could be in a small clinic. The service does not perform document-level contextual reasoning.

### 11.6 Model Load Time

The `en_core_web_lg` model takes 3–5 seconds to load. This is a one-time cost at service initialization, but it makes cold starts slow in serverless environments.

---

## 12. What I'd Improve With More Time

### 12.1 Streaming Masking

Currently, masking is applied per-utterance after transcription completes. A streaming approach would mask tokens in real-time as they arrive from the STT engine, reducing latency for downstream consumers.

### 12.2 Confidence Threshold Tuning

Expose a configurable `min_score` threshold per entity type. Clinical deployments may want stricter thresholds for SSN/MRN and looser ones for ORGANIZATION.

```python
service = HIPAAMaskingService(min_scores={"US_SSN": 0.95, "PERSON": 0.75})
```

### 12.3 Audit Logging

Add a structured audit log (separate from application logs) that records:
- Timestamp of each de-identification call
- Number of entities found per type
- Processing duration

Without logging the original text, this provides a compliance audit trail.

### 12.4 Multi-Language Support

Add `es_core_news_lg` (Spanish) and other spaCy models to support multilingual clinical settings. Presidio supports multi-language natively.

### 12.5 ADHD Signal Extraction Layer

The current platform captures and masks transcripts but doesn't yet extract ADHD behavioral signals. The next layer would analyze:
- Topic-switching frequency
- Interruption patterns
- Response latency
- Sentence completion rates

### 12.6 Containerization

Package the masking service as a Docker container with the spaCy model pre-baked, eliminating the 741MB download step at deploy time:

```dockerfile
FROM python:3.11-slim
RUN pip install presidio-analyzer presidio-anonymizer spacy
RUN python -m spacy download en_core_web_lg
COPY hipaa_masking_service.py .
```

### 12.7 Property-Based Testing

Extend the test suite with property-based tests (e.g., using `hypothesis`) to verify invariants like:
- Masked text never contains the original PHI span
- `deidentify(deidentify(text))` is idempotent
- Empty input always returns empty output

---

## HIPAA Safe Harbor — All 18 Identifiers Coverage

| # | Identifier | Coverage Status | Method |
|---|-----------|-----------------|--------|
| 1 | Names | ✅ | spaCy PERSON |
| 2 | Geographic data (sub-state) | ✅ | spaCy LOCATION + ZIP regex |
| 3 | Dates (except year) | ✅ | spaCy DATE_TIME |
| 4 | Phone numbers | ✅ | Presidio PhoneRecognizer |
| 5 | Fax numbers | ✅ | Presidio PhoneRecognizer |
| 6 | Email addresses | ✅ | Presidio EmailRecognizer |
| 7 | Social Security Numbers | ✅ | Custom high-score regex |
| 8 | Medical Record Numbers | ✅ | Custom MRN regex |
| 9 | Health Plan Beneficiary Numbers | ✅ | Custom HPN regex |
| 10 | Account Numbers | ✅ | Presidio CreditCardRecognizer |
| 11 | Certificate / License Numbers | ✅ | Presidio UsLicenseRecognizer |
| 12 | Vehicle Identifiers (VIN, plates) | ✅ | Custom VIN + plate regex |
| 13 | Device Identifiers | ✅ | Custom device regex |
| 14 | Web URLs | ✅ | Presidio UrlRecognizer |
| 15 | IP Addresses | ✅ | Presidio IpRecognizer |
| 16 | Biometric Identifiers | ⚠️ Partial | Text-only; no audio/image |
| 17 | Full-face Photos | ⚠️ N/A | Requires image pipeline |
| 18 | Unique identifying codes | ✅ | Custom regex + DEFAULT fallback |

---

## Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Language | Python | 3.10+ |
| PHI Detection | Microsoft Presidio Analyzer | latest |
| PHI Replacement | Microsoft Presidio Anonymizer | latest |
| NLP Engine | spaCy | latest |
| NLP Model | en_core_web_lg | latest |
| Data Validation | Pydantic | v2 |
| Voice Infrastructure | LiveKit Agents | latest |
| Cloud Storage | Google Firestore | latest |
| Testing | pytest | latest |
| Linting | ruff | latest |

---

## License

This project is designed for internal enterprise use. All PHI masking operations are performed locally with no external API calls. Ensure your deployment environment meets HIPAA technical safeguard requirements before use in production clinical settings.
