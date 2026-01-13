# VSCode/Cursor 拡張機能 仕様書

## Terminal IME Switcher

### 概要
VSCode/Cursor の統合ターミナルにフォーカスが移動した際に、Microsoft IME の入力モードを自動的に半角英数に切り替える拡張機能。

---

## 要求仕様

### 機能要件

| ID | 要件 | 詳細 |
|----|------|------|
| F-01 | ターミナルフォーカス検知 | 統合ターミナルパネルにフォーカスが当たったことを検知する |
| F-02 | IME 半角切り替え | ターミナルフォーカス時に IME を半角英数モードに切り替え |
| F-03 | IME 復元（オプション） | ターミナルからフォーカスが外れた際に元の入力モードに戻す |
| F-04 | im-select 連携 | im-select.exe を使用して IME を制御 |
| F-05 | 設定可能 | im-select のパス、切り替え先の IME ID を設定可能 |

### 非機能要件

| ID | 要件 | 詳細 |
|----|------|------|
| NF-01 | パフォーマンス | フォーカス検知は即座に行い、体感遅延なし |
| NF-02 | プラットフォーム | Windows (WSL 含む) 対応必須 |
| NF-03 | 依存関係 | im-select.exe のみ（他のサードパーティ不要） |

---

## 設定項目（settings.json）

```json
{
  // im-select.exe のパス
  "terminalImeSwitcher.imSelectPath": "C:\\Windows\\im-select.exe",

  // ターミナルフォーカス時の IME（半角英数）
  "terminalImeSwitcher.terminalIME": "1033",

  // エディタフォーカス時の IME（日本語/ひらがな）
  "terminalImeSwitcher.editorIME": "1041",

  // フォーカスが外れた時に復元するか
  "terminalImeSwitcher.restoreOnBlur": true,

  // 機能の有効/無効
  "terminalImeSwitcher.enabled": true
}
```

---

## 技術仕様

### イベントフック

```typescript
// 使用する VSCode API
vscode.window.onDidChangeActiveTerminal    // ターミナル切り替え
vscode.window.onDidOpenTerminal            // ターミナル開く
vscode.window.onDidCloseTerminal           // ターミナル閉じる

// フォーカス検知（カスタム実装が必要）
vscode.window.onDidChangeWindowState       // ウィンドウ状態
vscode.window.onDidChangeTextEditorSelection // エディタ選択
```

### 課題
- **VSCode API の制限**: `onDidChangeActiveTerminal` はターミナル間の切り替えは検知するが、エディタ↔ターミナル間のフォーカス移動を直接検知する API がない可能性
- **代替案**: `window.activeTextEditor` の変化を監視し、undefined になった場合にターミナルにフォーカスがあると推測

---

## 動作フロー

```
[エディタで日本語入力中]
        |
        v
[ターミナルをクリック or Ctrl+`]
        |
        v
[拡張機能がフォーカス移動を検知]
        |
        v
[im-select.exe 1033 を実行]
        |
        v
[IME が半角英数モードに]
        |
        v
[ターミナルで半角入力可能]
```

---

## 優先度

| 優先度 | 機能 |
|--------|------|
| 必須 | ターミナルフォーカス時の半角切り替え |
| 高 | 設定でパス・IME ID をカスタマイズ |
| 中 | フォーカスが外れた時の復元 |
| 低 | macOS / Linux 対応 |

---

## 参考情報

### im-select.exe
- GitHub: https://github.com/daipeihust/im-select
- Windows での IME ID:
  - `1033`: 英語 (US)
  - `1041`: 日本語

### 既存の類似拡張機能
- [im-switcher](https://marketplace.visualstudio.com/items?itemName=liyincode.im-switcher) - ウィンドウフォーカス時の切り替え（ターミナルパネルには非対応）
- [VSCodeVim](https://github.com/VSCodeVim/Vim) - Vim モード切り替え時の IME 制御機能あり

---

## 開発メモ

### 調査が必要な項目
1. VSCode API でエディタ↔ターミナル間のフォーカス移動を検知する方法
2. `vscode.window.activeTextEditor` が undefined になるタイミング
3. ターミナルパネルがアクティブかどうかを判定する API

### 作成日
2026-01-14
