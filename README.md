# Deep Learning × Bioinformatics — Interactive Tutorial

**🌐 Live demo / 線上瀏覽**: <https://charlene717.github.io/dl-bioinfo-interactive-tutorial/>


雙語（繁中 / English）互動式深度學習教學，共 14 章節。

## 結構

```
dl-bioinfo-interactive-tutorial/
├── index.html              首頁（Hub）
├── styles.css              共用樣式
├── i18n.js                 中英切換
│
├── Part I · DL 核心 (8 章)
│   ├── introduction.html       Ch.1  導論
│   ├── neural-networks.html    Ch.2  神經網路基礎
│   ├── backpropagation.html    Ch.3  反向傳播
│   ├── optimization.html       Ch.4  優化器
│   ├── regularization.html     Ch.5  正則化
│   ├── cnn.html                Ch.6  CNN
│   ├── rnn-lstm.html           Ch.7  RNN/LSTM
│   └── transformer.html        Ch.8  Transformer
│
├── Part II · 生成模型 (2 章)
│   ├── autoencoder-vae.html    Ch.9  AE / VAE
│   └── gan-diffusion.html      Ch.10 GAN / Diffusion
│
├── Part III · 生物應用 (4 章)
│   ├── genomic-sequences.html  Ch.11 基因組序列
│   ├── protein-models.html     Ch.12 蛋白質結構/語言模型
│   ├── single-cell-dl.html     Ch.13 單細胞深度學習
│   └── drug-discovery.html     Ch.14 藥物開發
│
└── references.html         參考資料
```

## 特色

- **雙語**：點右上 EN / 中文 切換
- **互動模擬**：每章配 Chart.js 互動圖表
- **完整數學**：含 ELBO、DDPM、Attention、Backprop 等完整推導
- **PyTorch + TensorFlow** 雙範例
- **最新模型**：AlphaFold 3、ESM3、scGPT、DNABERT-2、Enformer 等 2024 模型

## 如何使用

直接在瀏覽器開啟 `index.html` 即可，無需安裝任何依賴（Chart.js 自 CDN 載入）。

© Charlene
