# 🤝 貢獻指南

感謝您有興趣改善「職場霸凌風險分析系統」！以下是參與貢獻的方式。

---

## 🐛 回報問題

發現 Bug 或有功能建議？請至 [GitHub Issues](../../issues) 提交：

- **Bug 回報**：描述重現步驟、預期行為、實際行為、瀏覽器版本
- **功能建議**：說明使用情境、解決什麼問題、預期的功能行為

---

## 🔧 提交程式碼

### 1. Fork 與 Clone

```bash
git fork https://github.com/YOUR_USERNAME/workplace-bullying-guard
git clone https://github.com/YOUR_FORK/workplace-bullying-guard.git
cd workplace-bullying-guard
```

### 2. 建立功能分支

```bash
git checkout -b feature/你的功能名稱
# 或
git checkout -b fix/你修正的問題
```

### 3. 開發與測試

```bash
# 本機開啟測試（需 localhost 以測試 Service Worker）
npx serve .
# 或
python -m http.server 8000
```

### 4. 提交 Pull Request

```bash
git add .
git commit -m "feat: 新增XXX功能"
git push origin feature/你的功能名稱
```

然後在 GitHub 上開啟 Pull Request，說明變更內容。

---

## 📋 Commit 訊息規範

請使用 [Conventional Commits](https://www.conventionalcommits.org/) 格式：

| 前綴 | 用途 |
|------|------|
| `feat:` | 新增功能 |
| `fix:` | 修正 Bug |
| `docs:` | 文件更新 |
| `style:` | 樣式調整（不影響功能） |
| `refactor:` | 重構（不新增功能也不修 Bug） |
| `law:` | 法條內容更新 |

範例：
```
feat: 新增會議逐字稿匯出功能
fix: 修正 iOS Safari 錄音無法啟動的問題
law: 更新職安法第22條之1說明
```

---

## 🗂️ 優先需要協助的領域

- [ ] **iOS Safari 語音辨識相容性**：Safari 目前不支援 Web Speech API，需要替代方案
- [ ] **多語系**：新增英文界面（適合外籍員工）
- [ ] **匯出功能**：分析結果匯出為 PDF 或 Word
- [ ] **法條更新**：若職安法相關子法規有更新，請協助更新法條內容
- [ ] **分析提示詞優化**：改善 AI Prompt 以提升分析準確度
- [ ] **無障礙（a11y）**：改善 ARIA 標籤與鍵盤操作支援

---

## ⚖️ 法條內容貢獻

若您發現法條內容有誤或已更新，請在 Issue 中：
1. 標記 `label: law-update`
2. 附上官方來源連結（勞動部官網、全國法規資料庫等）
3. 說明哪個條文需要修正

---

## 📄 授權聲明

提交貢獻即表示您同意將您的貢獻以 [MIT License](LICENSE) 授權。

感謝每一位貢獻者！🙏
