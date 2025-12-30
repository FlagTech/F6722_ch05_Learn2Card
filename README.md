# Learn2Card · BUGBOT 規範測試分支

> **⚠️ 本分支為測試分支**
> 
> 本分支專門用於 **測試和驗證 BUGBOT.md 程式碼審查規範**，不包含完整的專案功能開發。
> 
> ## 🎯 測試目的
> 
> 1. **驗證 BUGBOT.md 規範的有效性**  
>    測試定義在 `.cursor/BUGBOT.md`、`backend/.cursor/BUGBOT.md`、`frontend/.cursor/BUGBOT.md` 中的審查規範是否明確、可執行
> 
> 2. **測試 GitHub PR 自動審查流程**  
>    在 GitHub PR 中使用 BugBot 進行自動化程式碼審查，驗證 BugBot 能否：
>    - ✅ 正確偵測違反規範的程式碼（如使用 `pip` 而非 `uv`、空的錯誤處理等）
>    - ✅ 依據嚴重程度分類問題（🔴 嚴重、🟡 重要、🟢 建議）
>    - ✅ 提供明確的修正建議
> 
> 3. **完善審查規範文件**  
>    根據測試結果，持續優化 BUGBOT.md 規範，確保規則：
>    - ✅ 明確（不模糊）
>    - ✅ 可檢測（BugBot 能自動識別）
>    - ✅ 可執行（提供具體修正方法）
> 
> ## 🧪 測試重點項目
> 
> - 🔧 **套件管理器限制**：Backend 只能用 `uv`，Frontend 只能用 `npm`
> - 🚨 **空的錯誤處理檢測**：禁止 `except: pass` 等靜默失敗
> - 🌐 **繁體中文語言規範**：使用者可見訊息必須使用繁體中文
> - 📝 **Git Commit Message 格式**：`英文類別：繁體中文描述`
> - 📦 **依賴管理檔案規範**：Backend 只能用 `pyproject.toml`，Frontend 只能用 `package.json`
> - 🎯 **TypeScript 型別定義完整性**：避免 `any`、明確標註型別

---

## 📂 專案結構

```
Learn2Card/
├── frontend/                     # React + TypeScript 前端
│   ├── .cursor/
│   │   └── BUGBOT.md             # ⭐ Frontend 程式碼審查規範
│   ├── src/
│   │   ├── App.tsx               # 主要 UI 元件
│   │   ├── types.ts              # 型別定義
│   │   └── sampleDeck.ts         # 測試資料
│   ├── package.json              # npm 依賴管理
│   ├── tsconfig.json             # TypeScript 配置
│   └── vite.config.ts            # Vite 設定
│
├── backend/                      # Python 後端
│   ├── .cursor/
│   │   └── BUGBOT.md             # ⭐ Backend 程式碼審查規範
│   ├── main.py                   # 主程式
│   └── pyproject.toml            # uv 依賴管理
│
├── .cursor/
│   ├── BUGBOT.md                 # ⭐ 全域程式碼審查規範
│   └── rules/                    # 開發規則
│       ├── backend-rule.mdc      # Backend 技術棧規範
│       ├── frontend-rule.mdc     # Frontend 技術棧規範
│       └── commit-rule.mdc       # Git Commit 規範
│
├── .gitignore                    # Git 忽略規則
└── README.md                     # 本檔案
```

## 📋 BUGBOT 審查規範

本專案定義了三層審查規範，由 BugBot 在 GitHub PR 時自動檢查：

### 規範檔案

| 規範範圍 | 檔案位置 | 主要檢查項目 |
|---------|---------|------------|
| 🌐 **全域規範** | [`.cursor/BUGBOT.md`](.cursor/BUGBOT.md) | 空的錯誤處理、繁體中文語言規範、Git Commit Message 格式 |
| 🐍 **Backend 規範** | [`backend/.cursor/BUGBOT.md`](backend/.cursor/BUGBOT.md) | 套件管理器限制（只能用 `uv`）、依賴管理檔案、錯誤訊息語言 |
| ⚛️ **Frontend 規範** | [`frontend/.cursor/BUGBOT.md`](frontend/.cursor/BUGBOT.md) | 套件管理器限制（只能用 `npm`）、TypeScript 型別定義、Props 型別 |

### 問題嚴重程度

- 🔴 **嚴重問題**：禁止合併，必須修正
- 🟡 **重要問題**：強烈建議修正
- 🟢 **建議改善**：可選擇性改善

詳細規範內容請直接查看上述檔案。

---

## ⚙️ 環境需求

### Frontend
- **Node.js 18+**
- **套件管理器**：npm（不使用 yarn/pnpm）
- **技術棧**：React 18 + TypeScript + Vite 5

### Backend
- **Python 3.11+**
- **套件管理器**：uv（不使用 pip/poetry/conda）
- **依賴管理**：pyproject.toml

---

## 🧪 如何測試

### 建立 Pull Request

在 GitHub 建立 PR 時，BugBot 會自動審查程式碼，檢查是否違反 BUGBOT.md 中定義的規範。

---

## 📚 完整規範文件

詳細規範請直接查看：

- 📄 [全域規範](.cursor/BUGBOT.md)
- 📄 [Backend 規範](backend/.cursor/BUGBOT.md)
- 📄 [Frontend 規範](frontend/.cursor/BUGBOT.md)

---

## 🔄 測試流程

1. ✅ 撰寫 BUGBOT.md 規範
2. ✅ 故意寫一些違規程式碼
3. ✅ 建立 Pull Request
4. ✅ 觀察 BugBot 是否正確偵測並分類問題
5. ✅ 根據結果優化規範
6. 🔁 重複測試直到規範完善

---

## 授權

僅供內部測試使用。
