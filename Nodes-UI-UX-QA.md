The Piper Nodes Catalog must contain production-ready, high-quality nodes that are easy to understand, predictable in behavior, and composable inside pipelines.

Each node should feel self-documented, even for first-time users.

# Core UX/UI Principles

## 1. Clarity First
* **Inputs and outputs must be obvious**
  * No ambiguous naming
  * No overloaded fields without explanation
* **Node behavior must be predictable**
  * Same inputs → same outputs (except when randomness is intentional)
  * Side effects must be explicit

### 2. Minimal Cognitive Load
* Hide complexity by default
* Expose advanced options progressively
* Defaults should “just work” without configuration

## Node UX / UI Principles

### ✅ Clear Inputs & Outputs

* Inputs:
  * Human-readable names
  * Explicit data types (image, video, text, number, enum, boolean, JSON)
  * Constraints visible (min/max, required/optional)
* Outputs:
  * Clearly labeled
  * Consistent structure across runs
  * Stable schema (avoid breaking changes)

### ✅ Clear Node Behavior

* Short **behavior summary** visible in UI
* Deterministic vs non-deterministic behavior clearly stated
* Performance expectations (fast / slow / GPU-heavy) if relevant

---

## Node Quality Checklist

### 🌍 Internationalization (i18n)

Each node **must support i18n**:

* [ ] Title
* [ ] Short description (1–2 sentences)
* [ ] Inputs descriptions
* [ ] Outputs descriptions
* [ ] Enum labels and enum help texts

### 🖼 Node Thumbnail (Optional but Recommended)

* [ ] Square thumbnail (style-consistent with Piper) hosted at [HF](https://huggingface.co/PiperMy/Pipelines/tree/main/thumbnails)
* [ ] Visually hints at node purpose (image, video, AI, logic, etc.)

### ⭐ Featured Inputs/Outputs

* [ ] Mark **1–3 primary inputs** as `featured`
* [ ] Mark **main output** as featured
* Featured fields should:
  * Appear first
  * Be visually emphasized
  * Be enough to run the node in simple cases

### ⚙ Default Input Values

Defaults should allow **instant execution**.

* [ ] All non-required inputs have safe defaults
* [ ] Defaults are realistic and meaningful

**Mandatory rules:**

* [ ] `Seed = -1` by default (auto-random)
* [ ] Default prompt provided (non-empty, demonstrative)
* [ ] Default resolution / duration / steps set to reasonable values

## Advanced Node Standards (Strongly Recommended)

### 🧠 Smart Validation

* Input validation before execution
* Clear error messages (what + how to fix)
* No silent failures

---

### 📊 Metadata & Debugging

* Logs with payloads
* State if supported by node

### 🔒 Safety & Constraints

* Explicit limits (max size, max duration, max batch)
* Graceful handling of invalid or extreme inputs

## Node Definition Acceptance Criteria

A node is **catalog-ready** only if:

* ✅ Can be executed with **zero configuration**
* ✅ Is understandable without external documentation
* ✅ Works correctly in isolation **and** in pipelines
* ✅ Follows naming, defaults, and UX conventions
* ✅ Is safe to expose to non-technical users

---

## One-Sentence Rule

> **If a user cannot understand what a node does and successfully run it within 10 seconds, the node is not ready.**

# Generate images

Last checked date `13.01.2026`

| Provider            | Model                   | Checked | Capabilities                              |
|---------------------|-------------------------|---------|--------------------------------------------|
| Stability AI        | Stable Diffusion 3.5    | ⬜      | text-to-image, image-to-image              |
| Recraft             | Recraft V3              | ⬜      | text-to-image, image-to-image              |
| Recraft             | Recraft V3 SVG          | ⬜      | text-to-image, image-to-image, svg         |
| Recraft             | Recraft Vectorize       | ⬜      | text-to-image, image-to-image, svg         |
| Qwen / Alibaba      | Qwen Image              | ⬜      | text-to-image, image-to-image              |
| Google              | Google Nano Banana      | ⬜      | image-to-image                             |
| Google              | Google Nano Banana Pro  | ⬜      | image-to-image                             |
| Google              | Google Imagen 4         | ⬜      | image-to-image                             |
| Tencent (Hunyuan)   | Hunyuan Image           | ⬜      | image-to-image                             |
| Luma                | Luma Photon             | ⬜      | text-to-image, image-to-image              |
| Minimax             | Minimax Image 1         | ⬜      | text-to-image, image-to-image              |
| Runway              | Runway Gen4 Image       | ⬜      | text-to-image, image-to-image              |
| Ideogram            | Ideogram V3             | ⬜      | text-to-image, image-to-image              |
| Ideogram            | Ideogram V3 Character   | ⬜      | text-to-image, image-to-image              |
| Black Forest Labs   | FLUX Kontext            | ⬜      | text-to-image, image-to-image              |
| Bytedance           | Seedream                | ⬜      | text-to-image, image-to-image              |
| Bytedance           | Seededit 3              | ⬜      | text-to-image, image-to-image              |
| Pruna AI            | Z-Image Turbo           | ⬜      | text-to-image, image-to-image              |
