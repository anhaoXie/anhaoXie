<p><a href="https://anhaoxie.com/">
  <picture>
    <source media="(max-width: 600px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/spectrogram-mobile.webp">
    <img src="./assets/spectrogram.webp" width="100%" alt="Anhao Xie · Python backend and local-first AI. The spectrogram uses an 11-second speech sample from VideoNote.">
  </picture>
</a></p>

I'm **Anhao Xie** (谢安豪), a computer science undergraduate in Guangzhou. I build local-first AI tools in Python, with a focus on speech processing and 3D reconstruction on consumer hardware.

I'm looking for a **winter 2027 internship** in Python backend development or applied AI, preferably in Guangzhou.

[Field notes](https://anhaoxie.com/) · [wde23@foxmail.com](mailto:wde23@foxmail.com) · [中文](https://github.com/anhaoXie)

## [VideoNote](https://github.com/anhaoXie/videonote) · Speech practice

Import a video, filter the transcript by speaker and practice one line at a time with phoneme-level feedback. Once the models are downloaded, transcription, speaker diarization and pronunciation scoring run locally without cloud API keys.

<p><a href="https://github.com/anhaoXie/videonote/blob/main/docs/ARCHITECTURE.md">
  <picture>
    <source media="(max-width: 600px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/videonote-mobile.webp">
    <img src="./assets/videonote.webp" width="100%" alt="FastAPI accepts requests. SQLite stores job state. One worker runs inference and streams progress to the browser over SSE.">
  </picture>
</a></p>

One transcription job can saturate the CPU, so a single worker processes the queue in order. Server-sent events carry live updates. If you refresh the page, the backend reads the latest job state from SQLite.

[Design notes](https://anhaoxie.com/blog/videonote-local-first/) · [Worker code](https://github.com/anhaoXie/videonote/blob/main/videonote/core/jobs.py) · [Audio sample](https://github.com/anhaoXie/videonote/blob/main/samples/sample_speech.wav)

## [3DGS-CPU](https://github.com/anhaoXie/3dgs-cpu-port) · Tile seams

I implemented a differentiable rasterizer and nearest-neighbor distance computation in PyTorch to run the original 3D Gaussian Splatting scripts on a CPU. An early image-wide average suggested the seams were gone. A closer look showed a grid every 16 pixels.

<p><a href="https://github.com/anhaoXie/3dgs-cpu-port/blob/main/notes/kmax-ablation.md">
  <picture>
    <source media="(max-width: 600px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/tile-seams-mobile.webp">
    <img src="./assets/tile-seams.webp" width="100%" alt="Truck renderings from the same viewpoint. Across 251 training views the horizontal seam ratio fell from 3.10 to 1.19 to 1.04 at per-tile caps of 256, 1024 and 2048.">
  </picture>
</a></p>

I measured the mean horizontal gradient at tile boundaries relative to tile interiors. With the checkpoint and 251 training views held fixed, raising the per-tile Gaussian cap from 256 to 2048 brought the ratio **from 3.10 to 1.04**. The renderer can now choose the cap from a memory budget.

In a separate evaluation, PSNR averaged **15.40 dB** over 32 held-out views of Truck. The paper reports 23.14 dB across Train and Truck under a different training budget.

[Ablation study](https://github.com/anhaoXie/3dgs-cpu-port/blob/main/notes/kmax-ablation.md) · [Held-out metrics](https://github.com/anhaoXie/3dgs-cpu-port/blob/main/notes/eval/metrics_test_truck_eval_K1024_7000.json)

## More projects

**[TRACE](https://github.com/anhaoXie/trace-instrument) · Text contamination**　[Findings](https://github.com/anhaoXie/trace-instrument/blob/main/docs/FINDINGS.md)  
I generated eight types of text edits in Node.js and tested seven detectors across eleven corpora. For six edit types, the measured signal varied more with the detector than with the corpus.

**[DeskGuard](https://github.com/anhaoXie/DeskGuard) · Eye-rest reminders**　[Test log](https://github.com/anhaoXie/DeskGuard/blob/main/direct-uart/双板联调记录.md)  
A WS63 board received 1,775 valid frames from a K230 over UART in about five minutes. A fix for duplicate alerts passed offline tests. I still need to retest it with a user.

**[PlantTrace](https://github.com/anhaoXie/zhuji-kexun) · Greenhouse rover**　[Architecture](https://github.com/anhaoXie/zhuji-kexun/blob/main/docs/02-system-architecture.md)  
I led a team of nine building a rover that tracks disease history for individual plants. I designed the system, integrated the K230 and STM32 modules and tested the assembled rover.

**[Visa Photo Crop](https://github.com/anhaoXie/visa-photo-tool) · ID photos**　[Try it](https://visa.anhaoxie.com/)  
A TypeScript and Canvas tool for US, Schengen and Chinese visa photos. Cropping, alignment and export happen in the browser. Photos stay on your device.
