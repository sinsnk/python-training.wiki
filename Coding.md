## import文 は次の順番でグループ化

1. 標準ライブラリ
2. サードパーティに関連するもの
3. ローカルな アプリケーション/ライブラリ に特有のもの

## from <module> import * は避ける

## comment：文の終わりのピリオドの後は、二つスペースを入れる

## 命名規則
* `_single_leading_underscore`: “内部でだけ使う”
* `single_trailing_underscore_`: Python のキーワードと衝突するのを避けるために使われる規約
* `__double_leading_underscore`: クラスの属性に名前を付けるとき
* `__double_leading_and_trailing_underscore__`: ユーザーが制御する名前空間に存在する “マジック”オブジェクト または “マジック”属性

