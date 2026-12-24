# RevealDock｜多言語台詞の文字送りキューを揃える

[配布ZIPをダウンロード](./RevealDock-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 文字送りタイムラインPDF（配布ZIP内: `examples/dialogue-result/timeline.pdf`） · 表示内容一覧（配布ZIP内: `examples/dialogue-result/review.html`） · 方式と検証（配布ZIP内: `METHODS.md`） · [MIT](LICENSE)

ゲームの台詞を翻訳すると文字数や結合文字が変わり、演出イベントのキュー時刻に間に合わなくなることがあります。RevealDockは作者指定の書記素ごとの表示間隔と末尾の余韻条件を守りつつ、各言語で同じキュー終了tickになる案を選び、**現行キュー変更数を最少化**。ICUの拡張書記素境界で安全に計数したGodot用文字送りトラックの設計を出力します。既存の原稿・翻訳や演出音声は生成/変更しません。

## 見本

ZIPを展開してタイムラインまたはHTMLを開いてください。日本語「カフェへ 👩‍🚀 到着」と英語「Café 👩‍🚀! OK」の作例は最初のcueだけ4→5tick変更し、他の9・13tickは保持。結合アクセントe+U+0301やZWJ絵文字は途中で表示を区切りません。

- 対照: 後続固定cueのため前倒し（配布ZIP内: `examples/lookahead-result/review.html`） — 先に局所的に現行5を採用すると後続9が不可能。最初を4に変更。
- 言語単独なら成立、共通不可（配布ZIP内: `examples/conflict-result/review.html`） — 日本語1tick、英語3tickのみ。
- Godot 4.8で dialogue-project（配布ZIP内: `examples/dialogue-project/project.godot`） または lookahead-project（配布ZIP内: `examples/lookahead-project/project.godot`） を開いて実行。2言語のLabelと共通cueのテキストを一度再生します。AnimationPlayerのrevealをスクラブして確認できます。音声・音楽なし。

## 自分の台詞で

Python 3.10以降とICU i18nランタイム（C API利用）。外部通信なし。まずJSONを作り、新規出力名を指定。

```sh
python3 reveal_dock.py examples/dialogue.json my_review
```

- rate: 1～60 ticks/秒
- languages: 1～4言語ID、segments: 1～8個の順序付きcue区間
- current_end: 現行の絶対終了tick（厳密昇順、最大240）、end_choices: 1～16個の作者許可候補
- lines: 各言語ごとのtext、gaps、tail。gapsはICU拡張書記素クラスタ1個につき[min,max,preferred]、表示間隔は1～20tick。tailは最後のクラスタ表示からcueまでの[min,max,preferred]（0～20tick）。1区間1～24クラスタ。
- 結合文字等をまたぐ区間境界は禁止。右から左へ書く文字列・制御文字は対象外（ZWJは可）。

優先順位：現行cue変更数、cue移動量合計、各間隔優先値との差の絶対値総和、終了tick辞書順。出力はreport.json（実効キー、全文、codepoint数、cue、違反根拠）、timeline.svg、review.html。修正キーは成立時のみ。終了0=共通案、2=不可、1=入力エラー。他言語の翻訳は自動生成しません。

## 検証と範囲

ICU 76.1。独立内側オラクル320件・8,627間隔列、外側300件・4,923 cue経路・8,394間隔列。5試験。Godot 4.8の実TextServer境界31、AnimationPlayerの表示codepoint数・prefix照合48tick、共通cue24tick一致。実プロジェクト2本の起動も確認。

文字送りキーは書記素境界のcodepoint数に限定。GodotのLabelを使ったプロパティ・TextServer・保存シーンのヘッドレス検証であり、GPU実描画、フォントの絵文字表示、言語の視覚的読みやすさ、複雑な字形連結、音声同期、他エンジンは未確認。指定された区間間隔候補内の最適化です。
