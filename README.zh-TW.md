<p align="center">
  <img src="assets/alpha-fde-logo.jpeg" width="72" height="72" alt="AlphaFDE" />
</p>

<h1 align="center">Alpha-Nexus</h1>

<p align="center">
  本地優先、AI 原生的社媒多帳號矩陣、趨勢雷達與受控發布工作台
</p>

<p align="center">
  <a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · 繁體中文
</p>

<p align="center">
  <img alt="License" src="https://img.shields.io/static/v1?label=license&message=Closed--Source&labelColor=333333&color=666666" />
  <img alt="Architecture" src="https://img.shields.io/static/v1?label=architecture&message=Local--First&labelColor=333333&color=666666" />
  <img alt="Org" src="https://img.shields.io/static/v1?label=org&message=AlphaFDE&labelColor=333333&color=666666" />
</p>

---

> **閉源商業產品說明**：本儲存庫為 **Alpha-Nexus** 閉源商業產品的公開展示與技術說明頁，核心原始碼由 [AlphaFDE（阿爾法前沿部署服務）](https://github.com/Alpha-FDE) 私有維護，本儲存庫不含業務原始程式碼。

![Alpha-Nexus 產品控制台介面](assets/preview.png)

## 核心能力與安全邊界

- **本地優先架構**：業務資料庫（SQLite）、素材索引與帳號執行環境全數留存本機，無雲端後台與多租戶託管。
- **EgoLite 空間隔離**：每個帳號與任務皆於獨立隔離的 EgoLite 瀏覽器空間運作，登入態與 Cookie 不匯出、不離開本機裝置。
- **23 項平台目錄與分級執行**：內建創作後台、出海社媒與影音平台目錄，支援明確 Dry-Run 契約校驗。
- **人工接管與受控審批**：登入、雙重驗證（2FA）與創作後台發布預設由人工接管確認；高敏感度送出須綁定凍結單目標計畫與單次審批。
- **趨勢雷達與內容資產庫**：支援產業賽道訊號採集、多語系素材切片管理與本地可複用片庫沉澱。

## 官網與合作

- 產品矩陣：[alphafde.cn/products](https://alphafde.cn/products)
- 方案諮詢：[alphafde.cn](https://alphafde.cn)
- 組織主頁：[github.com/Alpha-FDE](https://github.com/Alpha-FDE)
