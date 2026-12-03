# NE STUDIO のプラグイン

NE STUDIO を AI アプリから使うためのプラグインを配るリポジトリです。

**このリポジトリのファイルを手で編集しないでください。** 中身は NE STUDIO 本体のリポジトリの生成物のうち、本番に出たバージョンをコピーしたものです。ここで直しても、次の同期で上書きされます。変えるときは、本体のリポジトリの生成器を直します。

| 場所 | 使うアプリ |
|---|---|
| `.claude-plugin/marketplace.json` と `plugins/claude-code/` | Claude アプリ / Claude Code |
| `.agents/plugins/marketplace.json` と `plugins/agent-plugins/` | Codex / ChatGPT デスクトップ |

Claude Code と Codex は、会社が NE STUDIO の「AI から使う(MCP)」の画面で「この PC のアプリからの接続」を許していないと接続できません。許していないと、許可画面で断られます。

秘密の値は入っていません。接続は、各アプリから NE STUDIO の許可画面を通して行います。
