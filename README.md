# my-portfolio
# 個人簡歷網站（Single Page Portfolio）

本專案為個人簡歷單頁網站，呈現個人簡介、專業技能、學習經歷時間軸與專案作品集，並透過 Git / GitHub 分支管理、Pull Request、A/B 測試與版本回復流程完成開發與部署。

## 線上預覽
- **GitHub Pages 網址**：https://Kyosaka411.github.io/my-portfolio/

## 網站功能與技術
- **技術棧**：HTML5、CSS3（Flexbox / Grid）
- **響應式設計**：支援桌機與行動裝置（寬度小於 600px 自動切換為單欄排版）
- **互動效果**：導覽列錨點平滑捲動、卡片與按鈕 Hover 過場動畫

## A/B 版本實驗說明（Skills 區塊）
本專案針對技能展示區分別建立 `feature/skills-bars`（版本 A：進度條）與 `feature/skills-tags`（版本 B：標籤雲）兩個分支並各自建立 Pull Request：

<!-- ▼ 請依你實際合併的版本，保留其中一段並刪除另一段 ▼ -->

**【若你合併的是版本 A：進度條版】**
- **採用版本**：版本 A（進度條版，`feature/skills-bars`）
- **採用原因**：進度條能以百分比直覺呈現各項技能的熟練程度，視覺結構工整，與下方時間軸及卡片版面風格一致。
- **未採用原因**：版本 B（標籤雲版，`feature/skills-tags`）雖然能列出較多技能關鍵字，但較難快速區分每項能力的掌握深度，因此保留 PR 未合併作為對照紀錄。

**【若你合併的是版本 B：標籤雲版】**
- **採用版本**：版本 B（標籤雲版，`feature/skills-tags`）
- **採用原因**：標籤雲能同時呈現程式技術與跨領域軟實力，搭配不同字級與 Hover 放大互動效果，在手機版閱讀上也更簡潔輕巧。
- **未採用原因**：版本 A（進度條版，`feature/skills-bars`）的百分比數值較為主觀且佔用較多垂直空間，因此保留 PR 未合併作為對照紀錄。

---

## 版本回復（Git Revert）說明
我在這次作業中使用 `git revert` 回復某個 commit，原因是嘗試在 `style.css` 調整網頁背景為亮黃色（`style: test bright yellow background color`）後，發現整體對比度過高且影響文字閱讀體驗，因此使用 `git revert` 安全還原回原本的淺灰白配色，同時完整保留 Git 的修改歷史紀錄。
