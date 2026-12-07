### Hi, I'm Mohamed Hafez 👋

**Computer-vision & ML systems engineer · Riyadh, Saudi Arabia**

I turn computer-vision, speech and document-AI models into systems that run on real cameras, real GPUs and real data: on-prem, hardware-accelerated, and measured honestly. Most of my recent work is Arabic-first and built for Saudi deployments.

🌐 **Portfolio:** [hep1998630.github.io](https://hep1998630.github.io): full write-ups, including client work whose code is private<br>
💼 **LinkedIn:** [mohamed-hafez-mohamed](https://www.linkedin.com/in/mohamed-hafez-mohamed)<br>
📫 **Email:** mohamad1998630@gmail.com

---

#### What I've been building

- **License-plate recognition for Saudi plates**: 97% read precision on a real weighbridge camera. Profiling took live reads from 43 to 97 on the same footage.
- **On-prem clinical scribe**: a recorded doctor–patient encounter becomes a physician-approved draft note. It runs on local Whisper, pyannote and a local LLM, with nothing leaving the hospital.
- **Multi-camera intrusion detection**, plus the GStreamer/NVDEC **video transport framework** underneath it.
- **Bilingual document AI**: benchmarked 17 model configurations for Arabic invoice extraction.

#### Open source

| Project | What it is |
|---|---|
| [doc-mind](https://github.com/hep1998630/doc-mind) | Arabic/English invoice and receipt extraction: vision-LLM or OCR → LLM behind one interface, with a benchmark harness |
| [astream](https://github.com/hep1998630/astream) | Audio transport for speech systems: RTSP / mic / file → standard 16 kHz float32 PCM, with gap reporting and reconnection |
| [lpr](https://github.com/hep1998630/lpr) | Plate-corner annotation tool: SAM-assisted with a classical-CV fallback, exports to YOLO-keypoint / JSON / CSV |
| [family](https://github.com/hep1998630/family) | Arabic RTL family-tree web app (Next.js + Supabase), co-developed |
| [Real-ESRGAN-aws](https://github.com/hep1998630/Real-ESRGAN-aws) | Real-ESRGAN super-resolution deployed on AWS, with a walkthrough blog post |

#### Toolbox

`Python` · `YOLOX` · `YOLOv9` · `ByteTrack` · `SAM` · `Whisper` · `pyannote` · `GStreamer` · `NVDEC/NVENC` · `ONNX Runtime` · `TensorRT` · `MediaMTX` · `FastAPI` · `Pydantic` · `Docker` · `AWS SageMaker`
