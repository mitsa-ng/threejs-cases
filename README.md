# Three.js Cases · 四個完整 3D 遊戲

四個用 Three.js 做的完整遊戲，全部模型、材質程序化生成，配樂由 ACE Music 生成。
每個案例都有**起承轉合四幕故事模式**（目標、對話、存檔、結局）＋自由模式，
寫實精度 PBR 材質（法線／粗糙度貼圖、環境反射、軟陰影）。
直接開 GitHub Pages 就能玩：https://mitsa-ng.github.io/threejs-cases/

| # | 遊戲 | 故事 | 操作 |
|---|------|------|------|
| 1 | [向日葵單車之旅](01-sunflower-cycling/) | 奶奶託你把信送到漂浮城堡：收集種子、幫農夫、暴風雨吹走紅斗篷、雨後彩虹種花送達 | W 踩踏、S 煞車、A/D 轉向、Shift 衝刺、空白鈴鐺、E 互動 |
| 2 | [灰燼大教堂](02-dark-cathedral/) | 失憶騎士收集記憶碎片，守門騎士原來是百年前的自己，二選一結局＋NG+ | WASD、Shift 奔跑、空白翻滾、點擊/J 攻擊、Q 鎖定、F 喝藥、E 互動 |
| 3 | [Pelican Vice 鵜鶘灣](03-pelican-vice/) | 阿鵜欠債搶車、灣區新星、被出賣四星圍捕、搶黃金低趴車快艇逃脫 | W/S 前進煞車、A/D 轉向、Shift 衝刺、F 踢、E 搶車、Esc 暫停 |
| 4 | [海之終站](04-ocean-terminus/) | 新任站長第一天上班、收集旅客回憶、暴風雨夜點亮燈塔、黎明末班車 | WASD 走動、拖曳視角、Shift 快走、E 互動、H 攝影模式（自由觀景） |

## 配樂（ACE Music 生成，情境切換）

每案 2 首 BGM，大教堂與海之終站另有 OST 主題，共 10 首，依劇情幕／戰鬥／通緝狀態 crossfade。

## 本機執行

```bash
npx serve .
# 或
python3 -m http.server 8000
```

開 `http://localhost:8000/` 選遊戲。建議桌機 Chrome，手機有觸控按鈕，卡頓切「中」畫質。

## 技術說明

- Three.js `0.160.0` CDN importmap；模型／紋理／音效（合成環境音）全程序化，BGM 為 ACE Music 生成 MP3。
- PBR 貼圖工廠（diffuse＋Sobel 法線＋roughness）、PMREM 環境光、ACES 色調映射、InstancedMesh、靜態幾何合併。
- 故事進度 localStorage 存檔，可續玩；自由模式保留沙盒玩法。
