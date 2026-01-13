# Terminal IME Switcher - VSCode/Cursor 拡張機能 実装計画

## 概要
ターミナルパネルにフォーカスが移動したら IME を半角英数に切り替え、エディタに戻ったら日本語に復元する VSCode/Cursor 拡張機能。

## プロジェクト配置
```
/home/hkohashi/smartcall/vscode-extensions/terminal-ime-switcher/
```

---

## 実装ステップ

### Step 1: プロジェクト初期化
```bash
mkdir -p /home/hkohashi/smartcall/vscode-extensions/terminal-ime-switcher
cd /home/hkohashi/smartcall/vscode-extensions/terminal-ime-switcher
npm init -y
npm install --save-dev @types/vscode @types/node typescript @vscode/vsce
```

### Step 2: 設定ファイル作成
| ファイル | 内容 |
|----------|------|
| `package.json` | 拡張機能マニフェスト、設定項目定義 |
| `tsconfig.json` | TypeScript コンパイル設定 |
| `.vscode/launch.json` | デバッグ設定 |
| `.vscode/tasks.json` | ビルドタスク |
| `.vscodeignore` | パッケージング除外設定 |

### Step 3: ソースコード実装
| ファイル | 役割 |
|----------|------|
| `src/extension.ts` | エントリーポイント、イベントリスナー登録 |
| `src/focusDetector.ts` | フォーカス検出ロジック |
| `src/imeSwitcher.ts` | im-select.exe 呼び出し |
| `src/config.ts` | 設定管理 |

### Step 4: ビルド・テスト
```bash
npm run compile
# F5 でデバッグ起動
```

### Step 5: パッケージング・インストール
```bash
vsce package
cursor --install-extension terminal-ime-switcher-0.1.0.vsix
```

---

## 技術的ポイント

### フォーカス検出方法
VSCode API には「ターミナルがフォーカスを持つか」を直接判定する API がないため、以下の組み合わせで推測：

```typescript
// editor が undefined && activeTerminal が存在 → ターミナルにフォーカス
vscode.window.onDidChangeActiveTextEditor((editor) => {
  if (!editor && vscode.window.activeTerminal) {
    // ターミナルにフォーカスがあると推測
    switchToEnglish();
  } else if (editor) {
    // エディタにフォーカス
    switchToJapanese();
  }
});
```

### IME 切り替え
```typescript
import { execFile } from 'child_process';

execFile('im-select.exe', ['1033'], { timeout: 5000 }, (error) => {
  // エラーハンドリング
});
```

---

## 設定項目

```json
{
  "terminalImeSwitcher.enabled": true,
  "terminalImeSwitcher.imSelectPath": "C:\\Windows\\im-select.exe",
  "terminalImeSwitcher.terminalImeId": "1033",
  "terminalImeSwitcher.editorImeId": "1041",
  "terminalImeSwitcher.restoreImeOnEditorFocus": true,
  "terminalImeSwitcher.debugLog": false
}
```

---

## 作成するファイル一覧

```
vscode-extensions/terminal-ime-switcher/
├── .vscode/
│   ├── launch.json
│   └── tasks.json
├── src/
│   ├── extension.ts
│   ├── focusDetector.ts
│   ├── imeSwitcher.ts
│   └── config.ts
├── package.json
├── tsconfig.json
├── .vscodeignore
├── .gitignore
└── README.md
```

---

## 検証方法

1. **ビルド確認**: `npm run compile` がエラーなく完了
2. **デバッグ起動**: F5 で Extension Development Host が起動
3. **動作テスト**:
   - エディタで日本語入力 → ターミナルクリック → IME が半角に切り替わる
   - ターミナルから エディタクリック → IME が日本語に戻る
4. **設定変更**: settings.json で `enabled: false` にしたら動作が停止
5. **パッケージング**: `vsce package` で .vsix ファイル生成
6. **インストール**: `cursor --install-extension` でインストール成功

---

## 制限事項

- サイドバー（エクスプローラー等）にフォーカスがある場合も「ターミナル」と誤検知する可能性あり
- im-select.exe が事前にインストールされている必要あり
- Windows (WSL 含む) のみ対応

---

## 関連ドキュメント

- [仕様書](./VSCODE_IME_SWITCHER_SPEC.md)
