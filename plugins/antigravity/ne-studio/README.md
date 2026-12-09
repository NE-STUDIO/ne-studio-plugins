# NE STUDIO

ネクストエンジンと NE STUDIO を、AI アプリから使えるようにします。受注の確認や書き換え、業務アプリ作りを AI に頼めます。

## 入れ方

このプラグインのフォルダを含むリポジトリを、clone するか ZIP でダウンロードして展開します。展開したフォルダの直下で、ターミナルから次の 1 行を打ちます。

`agy plugin install ./plugins/antigravity/ne-studio`

## 使い方

プラグインを入れた後、AI アプリから NE STUDIO に接続します。接続のときに NE STUDIO の許可画面が開くので、ログインして接続を許可してください。

ターミナルの Antigravity では、許可の後にブラウザに出たコードをコピーし、ターミナルに貼り付けます。

## 要る準備

NE STUDIO のアカウントが要ります。

## 接続先と送るもの

このプラグインがつなぐ先は、次の 1 つだけです。

<https://mcp.studio.ne-inc.jp/mcp>

AI アプリは、依頼の文と操作の引数を NE STUDIO に送ります。

## In English

This plugin lets you use Next Engine and NE STUDIO from AI apps. You can ask the AI to check or update orders and to build business apps.

To install, clone or download the repository that contains this folder, and run the install line above from the top of the repository.

After you install the plugin, connect to NE STUDIO from your AI app. The NE STUDIO consent screen opens, so sign in and allow the connection. In Antigravity in a terminal, copy the code shown in the browser after you allow the connection, and paste it into the terminal.

You need an NE STUDIO account.

The plugin connects only to the endpoint listed above. Your AI app sends your requests and the arguments of each operation to NE STUDIO.

## ライセンス / License

MIT
