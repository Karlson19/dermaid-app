# DERM-AID

**Offline, fairness-aware skin lesion screening for Android.**

Caring for your skin, one image at a time. Built to work equally well across all
skin tones.

## Download

**[Get the latest release](https://github.com/Karlson19/dermaid-app/releases/latest)**

Download `dermaid-v2.0-arm64.apk`, open it on your phone, and allow
"install from this source" if Android asks. Using a very old phone? Use the
`arm32` build instead.

## Works with no internet

The AI model runs entirely on your phone. Photos never leave the device, and no
account or connection is required. After installing, the home screen shows an
**"Offline ready"** badge to confirm the on-device model loaded.

## What it does

- Screens skin lesions across **7 classes**: Actinic Keratosis, Basal Cell
  Carcinoma, Benign Keratosis, Dermatofibroma, Melanoma, Melanocytic Nevus and
  Vascular Lesion
- Ranked diagnosis with confidence scores
- **Grad-CAM heatmap** showing which part of the image drove the result
- Shareable **PDF report** with patient details, confidence chart, heatmap and
  per-skin-tone fairness metrics
- Local history of past analyses, stored only on the device

## How it works

An EfficientNet-B3 with a shared projection trunk feeding two heads: a lesion
classifier and a Fitzpatrick skin-tone adversary trained through a gradient
reversal layer, so the features it classifies from carry as little skin-tone
signal as possible. Only the lesion head is used at inference. The model is
bundled in the APK and executed with ONNX Runtime.

## Important

DERM-AID is a **screening aid, not a medical diagnosis**. Every result must be
reviewed by a qualified clinician. Clinical judgement, patient history and
dermoscopic examination take precedence. Never delay urgent care because of a
result shown here.

---

Kwame Nkrumah University of Science and Technology,
Department of Computer Engineering.
