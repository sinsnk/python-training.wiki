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
* クラスの名前には通常 CapWords 方式
* 例外の名前の最後に “Error” 
* インスタンスメソッドのはじめの引数の名前は常に self 
* クラスメソッドのはじめの引数の名前は常に cls
* 全ての定数は大文字で書き、単語をアンダースコアで区切る MAX_OVERFLOW や TOTAL
* 式を返しているreturn文が関数の中にある場合、値を何も返さないreturn文は 明示的に return None と書く
* キャッチした例外を特定の名前に結びつける場合、例外に明示的に名前を付ける書き方を使う

```
try:
    process_data()
except Exception as exc:
    raise DataProcessingFailedError(str(exc))
```