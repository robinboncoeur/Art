# Story Arc

<hr class="section-break strong" />





## # Local AI Voice Design Studio
**Planned commencement: 24 December 2026**

## 1. Background

Following difficulties with ElevenLabs, I have been exploring alternative AI speech synthesis platforms.

Fish Audio has demonstrated impressive speech quality and emotional expression, comparable to ElevenLabs in my initial tests. However, its voice library lacks convenient accent filtering.

Rather than relying exclusively on commercially supplied voices, I want to develop original, recognisable voices for my fictional characters and retain those voices independently of any commercial platform.

## 2. Primary objective

Install Qwen3-TTS VoiceDesign locally in an isolated Docker container.

Use Qwen to design original synthetic voices, which can subsequently be used as reference recordings for voice cloning and expressive dialogue generation in Fish Audio.

**Qwen3-TTS is the casting studio; Fish Audio is the recording studio; REAPER is the production studio.**

## 3. Existing hardware and environment

- Operating system: Linux Mint 22.3
- Processor: Intel Core i5
- GPU: NVIDIA RTX 4060 Ti
- VRAM: 16 GB
- System RAM: 64 GB
- NVIDIA driver: 580.196.07
- Docker with NVIDIA GPU support
- Dedicated 8 TB drive for large AI models and associated resources
- Existing ComfyUI installation
- Existing FramePack Studio Docker installation
- REAPER for audio editing and production
- VCTK speech corpus (approximately 10 GB, downloading)

Existing applications and Python environments must not be disrupted.

## 4. Initial model

**Qwen3-TTS-12Hz-1.7B-VoiceDesign**

Official repository:
https://github.com/QwenLM/Qwen3-TTS

Initially, install only the VoiceDesign model. Additional Qwen models, including Base for local voice cloning, can be considered later.

## 5. Technical objectives

- [ ] Review current official Qwen3-TTS documentation.
- [ ] Confirm compatibility with the existing NVIDIA driver and GPU.
- [ ] Establish actual VRAM and system RAM requirements.
- [ ] Identify a suitable browser-based interface.
- [ ] Create an isolated Docker container and Compose configuration.
- [ ] Store model weights persistently on the 8 TB drive.
- [ ] Bind-mount reference audio and output directories.
- [ ] Restrict the interface to localhost initially.
- [ ] Confirm GPU acceleration.
- [ ] Generate and export the first synthetic voice as WAV.
- [ ] Document the installation and configuration for future maintenance.

## 6. Voice design objectives

Investigate how effectively natural-language instructions can control:

- Regional accent
- Perceived vocal age
- Vocal register
- Timbre and resonance
- Articulation
- Cadence and rhythm
- Personality
- Emotional expression
- Consistency between generations

Generate several candidates using identical dialogue to facilitate meaningful comparisons.

## 7. First character: Celeste

Initial experimental voice description:

> A nineteen-year-old English woman with a cultivated, contemporary Received Pronunciation accent. A warm, moderately low feminine register, clear articulation and a naturally composed manner. Her confidence is effortless rather than theatrical. There is a subtle musicality to her speech, with occasional dry amusement. She conveys authority without needing to raise her voice. Youthful but never girlish.

This description is a starting point, not a final specification.

## 8. Fish Audio integration

- [ ] Verify Fish Audio's terms concerning externally generated synthetic reference voices.
- [ ] Establish recommended reference audio duration and format.
- [ ] Upload an original Qwen-generated voice.
- [ ] Test voice cloning fidelity.
- [ ] Compare accent, timbre and cadence against the original.
- [ ] Test emotional direction using character dialogue.
- [ ] Assess consistency across multiple generations.
- [ ] Compare results with Chatterbox and native Qwen output.

Cross-platform voice fidelity remains an untested assumption.

## 9. Proposed character voice archive

Each character should eventually have a dedicated directory containing:

- Canonical reference recordings
- Neutral dialogue
- Warm or affectionate dialogue
- Firm or authoritative dialogue
- Amused dialogue
- Voice description
- Generation settings
- Model and version information
- Licensing and provenance information

Potential characters include Celeste, Charlie, Charlotte, Bree, Tahlia, Leah and Lucy.

The archive should remain independent of commercial speech synthesis providers.

## 10. VCTK corpus

Use VCTK primarily as an accent and speech research resource.

A possible future project is a lightweight local Flask application for auditioning speakers, filtering by accent, age and gender, and maintaining a shortlist.

Verify applicable licensing and speaker consent before using any human recordings for voice cloning.

## 11. Longer-term possibilities

- Local Qwen3-TTS voice cloning
- Fish Speech S2-Pro
- Quantised speech synthesis models
- A searchable local voice catalogue
- Character-specific emotional reference libraries
- Multi-character dialogue production
- Integration with existing image and video generation workflows

These are secondary objectives, not requirements for tomorrow.

## 12. Guiding principle

Treat character voices in the same way as canonical character faces: deliberately designed, carefully selected, documented, archived and reusable.

The objective is creative independence, not simply replacing one subscription with another.

Proceed incrementally, verifying each stage before moving to the next.


<hr class="section-break strong" />













<!-- Images References -->

--8<-- "includes/image-references.md"

🌷

<hr class="section-break strong" />
