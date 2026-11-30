# PLaMo 論文翻訳

学術論文PDFを翻訳するWebアプリです。PDFからテキストを抽出（pdf.js）し、ローカルLLMの PLaMo-3-Translate を Ollama 互換API経由で呼び出して翻訳します。用語集（glossary）と文体（form）を指定できる、PLaMo専用タグ形式のプロンプトを組み立てる設計です。

自宅PC上のモデルとブラウザ側バックエンドの自動切替に対応しています。単一HTMLで実装。
