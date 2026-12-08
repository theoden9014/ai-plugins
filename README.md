# ai-plugins

Claude Code と Codex の両方からインストールできるプラグイン集。

## 収録プラグイン

| プラグイン | 内容 |
| --- | --- |
| `doc-quality` | すべての文書に適用する品質基準。文書を書く、書き直す、校正する、レビューするときに使うスキル |

## インストール

### Claude Code

```bash
claude plugin marketplace add theoden9014/ai-plugins
```

```bash
claude plugin install doc-quality@ai-plugins
```

### Codex

```bash
codex plugin marketplace add theoden9014/ai-plugins
```

```bash
codex plugin add doc-quality@ai-plugins
```

## 構成

```text
.claude-plugin/marketplace.json      # Claude Code 用マーケットプレイス定義
.agents/plugins/marketplace.json     # Codex 用マーケットプレイス定義
plugins/
  doc-quality/
    .claude-plugin/plugin.json       # Claude Code 用マニフェスト
    .codex-plugin/plugin.json        # Codex 用マニフェスト
    skills/doc-quality/SKILL.md      # 両者で共有するスキル本体
```

スキル本体（`SKILL.md`）は 1 つだけ置き、Claude Code と Codex のマニフェストが同じディレクトリを参照する。
