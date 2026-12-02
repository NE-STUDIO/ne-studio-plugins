# NE STUDIO

ネクストエンジンと NE STUDIO を、AI アプリから使えるようにします。受注の確認や書き換え、業務アプリ作りを AI に頼めます。

## 入れ方

Claude Code では、次の 1 行で入れます。

`/plugin install ne-studio --marketplace NE-STUDIO/ne-studio-plugins`

## 使い方

プラグインを入れた後、AI アプリから NE STUDIO に接続します。接続のときに NE STUDIO の許可画面が開くので、ログインして接続を許可してください。

Claude Code のように利用者の PC の上で動くアプリは、会社が NE STUDIO の「AI から使う(MCP)」の画面で「この PC のアプリからの接続」を許していないと接続できません。許していないと、許可画面で断られます。

## 要る準備

NE STUDIO のアカウントが要ります。

## 接続先と送るもの

このプラグインがつなぐ先は、次の 1 つだけです。

<https://mcp.studio.ne-inc.jp/mcp>

AI アプリは、依頼の文と操作の引数を NE STUDIO に送ります。

## In English

This plugin lets you use Next Engine and NE STUDIO from AI apps. You can ask the AI to check or update orders and to build business apps.

In Claude Code, install the plugin with the line in the install section above.

After you install the plugin, connect to NE STUDIO from your AI app. The NE STUDIO consent screen opens, so sign in and allow the connection. Apps that run on your own PC, such as Claude Code, can connect only when your company allows "この PC のアプリからの接続" on the "AI から使う(MCP)" screen of NE STUDIO. Otherwise the consent screen refuses the connection.

You need an NE STUDIO account.

The plugin connects only to the endpoint listed above. Your AI app sends your requests and the arguments of each operation to NE STUDIO.

## ライセンス / License

MIT

本文は同じフォルダの LICENSE にあります。 / The full text is in the LICENSE file in this folder.
