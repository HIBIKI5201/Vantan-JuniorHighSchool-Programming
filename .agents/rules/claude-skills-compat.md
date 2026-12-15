---
trigger: always_on
---

# Claude向けスキルの Antigravity (Gemini) での読み替え

このリポジトリのスキル（`.claude/skills/`）は `.agents/skills.json` 経由でそのまま読み込まれます。
スキル本文にある Claude Code 向けの表現は、以下のように読み替えて実行してください。

- **「Claudeが〜」**: 現在のエージェント自身（Antigravity / Gemini）として実行する
- **`Read` ツール（画像確認を含む）**: `read_file` を使用する（PNG等の画像もそのまま確認できる）
- **`Bash`（通常のコマンド実行）**: `run_command`（Windows PowerShell）を使用する。`ls -la` や `grep` などの Unix コマンド例は、PowerShell コマンドまたは同等の Node スクリプトに置き換えてよい
- **`Bash` の `run_in_background: true`（`vjp-shot-watch` の `wait` など）**: `run_command` を `WaitMsBeforeAsync: 500` で起動してバックグラウンド実行し、完了通知を待つ（ポーリングや `sleep` はしない）
- **コミットメッセージの `Co-Authored-By` や PR 署名行**: セッションで指定がなければ省略する
