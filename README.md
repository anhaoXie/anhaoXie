<p><a href="https://anhaoxie.com/">
  <picture>
    <source media="(max-width: 600px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/spectrogram-mobile.webp">
    <img src="./assets/spectrogram.webp" width="100%" alt="谢安豪 Anhao Xie · Python 后端与本地 AI 应用。频谱取自 VideoNote 的 11 秒语音样本。">
  </picture>
</a></p>

我是**谢安豪**，计算机科学与技术 2026 级本科生。我用 Python 开发本地 AI 应用，最近在做语音处理和三维重建。

寻找 **2027 年寒假实习**，方向为 Python 后端或 AI 应用开发，广州优先。

[工程手记](https://anhaoxie.com/)　·　[wde23@foxmail.com](mailto:wde23@foxmail.com)　·　[English](https://github.com/anhaoXie/anhaoXie/blob/main/README.en.md)

## [VideoNote](https://github.com/anhaoXie/videonote) · 本地视频跟读

按说话人筛选台词，逐句跟读，查看音素级反馈。模型下载后，转写、说话人分离和发音评分都能在本机运行，无需 API 密钥。

<p><a href="https://github.com/anhaoXie/videonote/blob/main/docs/ARCHITECTURE.md">
  <picture>
    <source media="(max-width: 600px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/videonote-mobile.webp">
    <img src="./assets/videonote.webp" width="100%" alt="FastAPI 接收请求，SQLite 保存任务，单个后台线程执行推理，SSE 将进度推送到浏览器。">
  </picture>
</a></p>

单个转写任务就能占满 CPU，所以我只用一个后台线程处理队列。SSE 实时推送进度，页面刷新后，后端从 SQLite 读回任务状态。

[后端设计与评分复核](https://anhaoxie.com/blog/videonote-local-first/)　·　[队列源码](https://github.com/anhaoXie/videonote/blob/main/videonote/core/jobs.py)　·　[语音样本](https://github.com/anhaoXie/videonote/blob/main/samples/sample_speech.wav)

## [3DGS-CPU](https://github.com/anhaoXie/3dgs-cpu-port) · 渲染接缝排查

我用 PyTorch 在 CPU 上实现了可微光栅器和近邻距离计算，让 3D Gaussian Splatting 的官方脚本在没有 NVIDIA 显卡的电脑上运行。起初看全图均值，我以为接缝已经消失。放大渲染图，每隔 16 像素仍有一道边界。

<p><a href="https://github.com/anhaoXie/3dgs-cpu-port/blob/main/notes/kmax-ablation.md">
  <picture>
    <source media="(max-width: 600px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/tile-seams-mobile.webp">
    <img src="./assets/tile-seams.webp" width="100%" alt="同一视角的卡车渲染对比。每块高斯上限 K 为 256、1024、2048 时，251 个训练视角的横向接缝比分别为 3.10、1.19、1.04。">
  </picture>
</a></p>

固定模型和 251 个训练视角后，我把每块保留的高斯数量上限从 256 提到 2048。图块边界与内部的横向梯度比从 **3.10 降到 1.04**，接缝明显减弱。渲染器现在也能按内存预算自动选择上限。

Truck 场景 32 个留出视角的平均 PSNR 为 **15.40 dB**。论文的 23.14 dB 是 Train 和 Truck 两个场景的均值，训练预算也不同。

[接缝消融实验](https://github.com/anhaoXie/3dgs-cpu-port/blob/main/notes/kmax-ablation.md)　·　[留出集数据](https://github.com/anhaoXie/3dgs-cpu-port/blob/main/notes/eval/metrics_test_truck_eval_K1024_7000.json)

## 更多项目

**[TRACE](https://github.com/anhaoXie/trace-instrument) · AI 文本污染实验**　[实验结果](https://github.com/anhaoXie/trace-instrument/blob/main/docs/FINDINGS.md)  
用 Node.js 构造 8 类文本改写，再用 11 组语料和 7 个检测器交叉测试。其中 6 类对检测器的选择更敏感。

**[DeskGuard](https://github.com/anhaoXie/DeskGuard) · 桌面用眼提醒器**　[联调记录](https://github.com/anhaoXie/DeskGuard/blob/main/direct-uart/双板联调记录.md)  
K230 与 WS63 通过串口直连，约 5 分钟内收到 1,775 个有效帧。重复提醒的修正已通过离线测试，待真人复测。

**[株迹可循](https://github.com/anhaoXie/zhuji-kexun) · 温室巡检车**　[系统架构](https://github.com/anhaoXie/zhuji-kexun/blob/main/docs/02-system-architecture.md)  
带领 9 人团队为每株苗建立巡检档案，追踪病害变化。我负责总体方案、K230 与 STM32 等模块的集成及整机联调。

**[Visa Photo Crop](https://github.com/anhaoXie/visa-photo-tool) · 签证照裁剪**　[在线使用](https://visa.anhaoxie.com/)  
用 TypeScript 和 Canvas 在浏览器内裁剪、对齐并导出照片，支持美签、申根和中国规格。照片无需上传。
