# 말꾸 クレジット

- 単語データ（data/*.json）：国立国語院「韓国語基礎辞典」（한국어기초사전, 2026年11月版）を加工。CC BY-SA 2.0 KR。
  加工内容：見出し語・品詞・語彙等級・原語・日本語対訳（複数の語義から抜粋）・日本語定義・用例1件・発音の抜き出し、品詞違いの統合、訳語表記の整理。
  この加工データも CC BY-SA 2.0 KR で提供します。
- 訳語の「補足」（data/sup.json）：辞典の訳語だけでは意味が伝わりにくい語に、Claude が追記したもの。公式の訳語はそのまま残しています。
- 出題順の参考：国立国語院「한국어 학습용 어휘 목록」（2003）公共ヌリ第1類型。
- 通信：PeerJS（MIT License）
- 文法コース：最初の19枚の説明と活用エンジンはClaude作成。それ以降の助詞・語尾・表現は韓国語基礎辞典（CC BY-SA 2.0 KR）を加工。
- アプリ本体：Claude作成
- 例文の解析：Kiwi（kiwipiepy, LGPL v3）で事前に形態素解析した結果を収録（解析器そのものは同梱していません）

## フォント（SIL Open Font License 1.1）
- Shippori Mincho — Copyright FONTDASU
- Gowun Batang — Copyright Yanghee Ryu
- Cormorant Garamond — Copyright Christian Thalmann
（@fontsource 経由で同梱。ライセンス全文: https://openfontlicense.org）
