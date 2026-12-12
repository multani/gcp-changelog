# Text-to-Speech

## 2026-12-09

### Deprecated

**Long Audio Synthesis deprecation**

Long Audio Synthesis (the `projects.locations:synthesizeLongAudio` method in
`v1` and `v1beta1`) is deprecated as of November 25, 2026, and will be shut
down on January 28, 2027. Starting January 28, 2027, requests to the
`synthesizeLongAudio` endpoint fail with HTTP `404` errors.

To migrate before January 28, 2027, split long text on the client side at
sentence or paragraph boundaries into chunks within the 5,000-byte per-request
system limit. Synthesize the chunks by using the `text:synthesize` method
([Create voice audio files](https://docs.cloud.google.com/text-to-speech/docs/create-audio)) or the
`StreamingSynthesize` gRPC method
([Synthesize speech with bidirectional streaming](https://docs.cloud.google.com/text-to-speech/docs/create-audio-text-streaming)),
and then concatenate the audio. For supported workloads, you can also use
[Gemini-TTS](https://docs.cloud.google.com/text-to-speech/docs/gemini-tts).

For more information, see
[Quickstart: Create long-form audio](https://docs.cloud.google.com/text-to-speech/docs/create-audio-text-long-audio-synthesis).

---
## 2025-12-30

### Feature

Chirp 3: HD voices now support speech synthesis in Preview for the Chinese (Hong Kong) `yue-HK` language. For more information, see [Chirp 3: Language Availability](https://cloud.google.com/text-to-speech/docs/chirp3-hd#language_availability).

---
## 2025-12-12

### Feature

Chirp 3: HD voices now support speech synthesis in Preview for the Punjabi (`pa-IN`) language. For more information, see [Chirp 3: Language Availability](https://cloud.google.com/text-to-speech/docs/chirp3-hd#language_availability).

---
## 2025-12-11

### Feature

Our latest Gemini TTS models are now available in more regions.

* `gemini-2.5-pro-tts`: global, us, eu
* `gemini-2.5-flash-tts`: global, us, eu, and northamerica-northeast1
* `gemini-2.5-flash-lite-preview-tts`: global, us, eu, and northamerica-northeast1

For more information on how to take advantage of the extended regional
availability, see the
[Gemini TTS](https://docs.cloud.google.com/text-to-speech/docs/gemini-tts#available_regions) page.

---
## 2025-11-10

### Feature

Chirp 3: HD voices now support speech synthesis in the following languages: `bg-BG`, `cs-CZ`, `et-EE`, `el-GR`, `he-IL`, `hr-HR`, `hu-HU`, `lt-LT`, `lv-LV`, `ro-RO`, `sk-SK`, `sl-SI`, and `sr-RS`. For more information, see [Chirp 3: Language Availability](https://cloud.google.com/text-to-speech/docs/chirp3-hd#language_availability).

---
## 2025-11-07

### Feature

Gemini TTS now supports synthesis for streaming requests. For more information, see the [Gemini TTS](https://docs.cloud.google.com/text-to-speech/docs/gemini-tts#perform_streaming_single-speaker_synthesis) page.

### Changed

Gemini TTS now supports relaxing safety filters for accounts with [monthly invoiced billing](https://docs.cloud.google.com/billing/docs/how-to/invoiced-billing). For more information, see the [Gemini TTS](https://docs.cloud.google.com/text-to-speech/docs/gemini-tts#relaxing_safety_filters) page.

---
## 2025-10-21

### Changed

Chirp 3: instant custom voice now supports voice cloning key generation in the `eu` and `us` regions. For more information, see the [Chirp 3: instant custom voice](https://docs.cloud.google.com/text-to-speech/docs/chirp3-instant-custom-voice#use_chirp_3_hd_voice_controls) page.

---
## 2025-10-17

### Feature

Chirp 3 HD now supports speech synthesis using SSML input. Supported SSML tags are: `<phoneme>`, `<p>`, `<s>`, `<sub>`, and `<say-as>`. For more information, see [Chirp 3 HD: SSML support](https://cloud.google.com/text-to-speech/docs/chirp3-hd#chirp3-hd-ssml).

---
## 2025-09-30

### Announcement

Gemini-TTS is [generally available (GA)](https://cloud.google.com/products?e=48754805#product-launch-stages) and provides support for 30 voices and over 70 locales. You can synthesize single or multi-speaker speech from short snippets to long-form narratives. You can precisely dictate style, accent, pace, tone, and even emotional expression using natural-language prompts.

For more information, see [Gemini TTS](https://cloud.google.com/text-to-speech/docs/gemini-tts). Give it a try in [Media Studio](https://console.cloud.google.com/vertex-ai/studio/media/generate;tab=audio).

---
## 2025-09-15

### Changed

Chirp 3: HD voices is available on the `asia-northeast1` endpoint. For more information, see [Chirp 3: HD voices](https://cloud.google.com/text-to-speech/docs/chirp3-hd).

---
## 2025-08-27

### Changed

Chirp 3: HD voices is available on the `europe-west2` endpoint. For more information, see [Chirp 3: HD voices](https://cloud.google.com/text-to-speech/docs/chirp3-hd).

### Changed

Chirp 3: instant custom voice supports the Chirp 3: HD voice controls for pace control, pause control, and custom pronunciations. For more information, see the [Chirp 3: instant custom voice](https://cloud.google.com/text-to-speech/docs/chirp3-instant-custom-voice#use_chirp_3_hd_voice_controls) page.

---
## 2025-08-21

### Changed

Chirp 3: Instant custom voice supports new input audio encodings `PCM`, `MP3`, and `M4A`, with any sample rate. For more information, see the [Chirp 3: Instant custom voice](https://cloud.google.com/text-to-speech/docs/chirp3-instant-custom-voice) page.

---
## 2025-07-24

### Changed

Chirp 3: HD voices now offers General Availability (GA) support for four additional Nordic languages: Danish (`da-DK`), Finnish (`fi-FI`), Norwegian Bokmål (`nb-NO`), and Swedish (`sv-SE`). For more information, see [Chirp 3: HD voices](https://cloud.google.com/text-to-speech/docs/chirp3-hd).

---
## 2025-06-18

### Changed

Chirp 3: Instant Custom Voice now extends support to ja-JP, now supporting more than 30 locales. For more information, check the [Chirp 3: Instant Custom Voice documentation](https://cloud.google.com/text-to-speech/docs/chirp3-instant-custom-voice).

---
