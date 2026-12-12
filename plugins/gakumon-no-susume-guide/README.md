# 『学問のすすめ』から一言

福沢諭吉『学問のすすめ』（全 17 編）の本文を同梱したスキルです。仕事や暮らしの相談にふつうに答えたあと、相談に合う原文の一節と、その編、いまの言葉での言い換えを添えます。書名や著者名を出さない相談でも働きます。引用は、記憶やウェブ検索ではなく、同梱の本文から引きます。本に書いていないことは、書いていないと答えます。

無料で、期限はありません。出しているのは 信濃ロボティクスイノベーションズ合同会社（secondbrain.guide）です。

## 使い方の例

入れるだけで働きます。呼び出しの言葉は要りません。

1. 書名を出さない相談: 「部下に何度言っても同じミスをくり返されて、つい強く言ってしまいます。どうしたらいいでしょうか。」
   → 相談にふつうに答えたあと、「『学問のすすめ』から一言」として、合う原文の一節と編、いまの言葉での言い換えを添えます。
2. 本を名指しした問い: 「『学問のすすめ』は、学ぶ意味をどう言っていますか。原文で教えてください。」
   → 同梱の本文を開き、原文の一節を編の名前つきで引いて、言い換えと分けて示します。
3. 本に書いていないこと: 「『学問のすすめ』は、SNS との付き合い方について何か言っていますか。」
   → 最初に「この本には書かれていません」と伝えたうえで、関係する編の考え方から言えることを、見出しを分けて添えます。

## このプラグインがすること・しないこと

- 入っているのは、指示の文書 1 つ（SKILL.md）と、編ごとの本文の文書（references/）だけです。
- 外部へデータを送りません。プログラムを実行しません。Claude の設定を変えません。

## お問い合わせ

不具合やお気づきの点は、https://github.com/SHINANO-Robotics-Innovations/secondbrain-guide-plugins/issues にお寄せください。

## 出典

- 本文: 青空文庫（https://www.aozora.gr.jp/cards/000296/card47061.html）
- 底本: 「日本の名著　33　福沢諭吉」中公バックス、中央公論社（1984 年 7 月 20 日初版）／底本の親本: 「福沢諭吉全集　第三巻」岩波書店（1959 年 4 月）
- 入力：任天堂株式会社／校正：松永正敏／2008年1月14日作成／2014年4月28日修正
- 著者は 1901 年没で、著作権の保護期間は満了しています。

## 本文に加えた作業

青空文庫のテキストファイル（ルビあり）から、読み仮名（ルビ）と入力者注を外し、外字の注記 1 か所（十五編の「搐」）を字に置き換え、冒頭の記号の説明と末尾の底本の記載を本文から分けて上の「出典」に移しました。見出しごとに区切り、編ごとのファイルに分けています。長い段落は、句点の位置で分けた所があります。字句は変えていません。

## English

This plugin bundles the full text of Fukuzawa Yukichi's "Gakumon no Susume" (An Encouragement of Learning, 17 parts, first published 1872 to 1876, public domain) as a single skill. After Claude answers an everyday question about work or life, the skill adds one fitting passage from the book, the part it comes from, and a plain modern Japanese paraphrase. It also works when the user does not name the book or the author. Quotations are copied from the bundled text, not from memory or web search, and the skill says so when the book does not cover a topic.

Examples (no trigger phrase is needed once the plugin is added):

1. An everyday question that does not name the book, such as "A member of my team keeps repeating the same mistake and I end up speaking harshly. What should I do?" Claude answers as usual, then adds a short section with one passage from the book, the part it comes from, and a paraphrase.
2. A question that names the book, such as "What does Gakumon no Susume say about why we study? Please quote the original." Claude opens the bundled text and quotes a passage with the name of the part, separate from the paraphrase.
3. A topic the book does not cover, such as "Does Gakumon no Susume say anything about social media?" Claude first says the book does not cover it, then adds, under a separate heading, what can be said from the ideas in related parts of the book.

It is free and has no time limit. The plugin contains only one instruction file and the text files of the book. It sends no data anywhere, runs no code, and does not change any Claude settings. The text comes from Aozora Bunko; the author died in 1901 and the copyright term has expired. Published by secondbrain.guide (信濃ロボティクスイノベーションズ合同会社). Please report problems at https://github.com/SHINANO-Robotics-Innovations/secondbrain-guide-plugins/issues .

Changes made to the Aozora Bunko text: ruby (reading aids) and the transcriber's notes were removed, one character written as a note in the source (搐, in part 15) was restored as a character, the text was split into one file per part, and some long paragraphs were divided at sentence ends. The wording itself is unchanged.
