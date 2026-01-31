# Snapdragon-AI-Stack 🚀

**Bridging the gap between SOTA AI research and Windows ARM64 hardware.**

Snapdragon-AI-Stack is a community-driven initiative dedicated to making the **Qualcomm Snapdragon X Elite/Plus** a first-class citizen in the world of Artificial Intelligence. We provide optimized models, pre-compiled binaries, and unified pipelines that leverage the **Hexagon NPU** for maximum performance and battery efficiency.

---

## 🏗️ The Pillars of the Stack

Our ecosystem is built on three core pillars to ensure developers can build, deploy, and scale AI on Windows ARM64 without friction:

### 1. 🎡 Wheel Factory
**The Build Engine.** We host native `win_arm64` wheels for critical AI libraries like **PyTorch**, **Torchaudio**, and **ONNX Runtime**. No more compilation errors; just `pip install`.
* *Key Repo:* `wheel-factory`

### 2. 🎙️ SnapNote
**SOTA Transcription & Diarization.** The first optimized pipeline for **Pyannote 3.1** and **Whisper Turbo** running entirely on the Qualcomm NPU. 
* *Key Repo:* `snap-note`

### 3. 📦 Optimized Model Zoo
**NPU-Ready Weights.** A collection of Hugging Face-ready models quantized specifically for the **Qualcomm QNN** execution provider.
* *Key Repo:* `models`

---

## 📈 Performance Mission

Traditional AI workloads on ARM laptops often suffer from thermal throttling and high power draw. Our mission is to offload these tasks to the NPU to achieve:
* **80% Lower CPU Overhead**
* **Substantial Battery Life Gains**
* **Deterministic, Real-Time Inference**

---

## 🛠️ Get Started

To use the stack in your project, point your pip configuration to our release index:

```bash
# Example: Installing our NPU-optimized PyTorch build
pip install torch --extra-index-url [https://github.com/Snapdragon-AI-Stack/wheel-factory/releases/latest](https://github.com/Snapdragon-AI-Stack/wheel-factory/releases/latest)
