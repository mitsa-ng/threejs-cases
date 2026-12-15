# Three.js Cases · 四個 3D 案例

四個用 Three.js 做的程序化 3D 遊戲／場景，全部模型、材質、音效皆以程式生成，無外部素材。
每個案例都是單一 `index.html`，開 GitHub Pages 或本機起一個靜態伺服器就能玩。

| # | 案例 | 內容 | 操作 |
|---|------|------|------|
| 1 | [向日葵花田騎行 Sunflower Cycling](01-sunflower-cycling/) | 吉卜力風第三人稱騎行：無盡向日葵田、丘陵、蜿蜒土路、電線杆、漂浮城堡島、紅披風 | W/↑ 踩踏、S/↓ 煞車、A/D 轉向、Shift 加速、空白鍵鈴鐺 |
| 2 | [魂系大教堂 Dark Cathedral](02-dark-cathedral/) | 暗黑奇幻 RPG：哥德大教堂、巨像、淹水庭院倒影、霧、鎧甲騎士與披風、篝火與敵人 | WASD 移動、Shift 奔跑、空白鍵翻滾、點擊/J 攻擊、E 篝火休息、F 喝藥 |
| 3 | [鵜鶘 GTA Pelican Vice](03-pelican-vice/) | 鵜鶘騎車搶車踢人：海濱大道、棕櫚、碼頭、巡邏追捕、通緝星、羽毛噴飛 | W/S 前進煞車、A/D 轉向、Shift 衝刺、F 踢、E 搶車、Esc 暫停 |
| 4 | [海之終站 The Ocean Terminus](04-ocean-terminus/) | 日式二次元海上車站：透明淺海 Shader、水下鐵軌、櫻花、列車進出站、燈塔、五種時段氛圍 | 拖曳旋轉、滾輪縮放、底部按鈕切換氛圍／鏡頭 |

## 本機執行

```bash
npx serve .
# 或
python3 -m http.server 8000
```

然後開 `http://localhost:8000/` 選案例。直接雙擊 HTML 也大多可跑，但建議用伺服器（ES module 載入較穩定）。

## 技術說明

- Three.js `0.160.0` 經 CDN importmap 載入（案例 4 原提示詞要求完全離線無 CDN；此 repo 統一走 CDN 以便 GitHub Pages 直接遊玩，其餘資源全部程序化生成、無外部請求）。
- 程序化建模 + Canvas 程序化紋理 + WebAudio 合成音效，無模型／貼圖／字型檔案。
- 陰影、ACES 色調映射、霧、粒子、InstancedMesh 植被回收，手機觸控按鈕（案例 1–3）。

## GitHub Pages

Repo Settings → Pages → Deploy from a branch → `main` / `(root)`，即可在
`https://mitsa-ng.github.io/threejs-cases/` 直接玩。
