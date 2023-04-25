# 特別なトークンとは

最初のいくつかのトークンの構成を特別なものにしたいという需要は多い。
例えばトークンIDの1から4は運営のコアメンバー保有分で、その画像のパーツの構成を固定したいといった事例はよくある。

画像を画像編集ソフトで手動で重ねて作成しても良さそうではあるが、ジェネレーターを利用して作成しなければメタデータは出力されないしファイル名の難読かなども行えない。

# バッドプラクティス

そこで、アセットフォルダのコピーを丸ごと作成し、該当するパーツのみを残したものにし設定ファイルはそのままコピーを用いる。
[アセットの管理](アセットの管理)で詳しく説明する`gen.sh`で以下のようにしたとすれば、意図したことは実現できる。

```sh
#!/usr/bin/env sh

mint bootstrap

mkdir Output
mint run magia summon Assets_00001 -q 1 -s 1 -o Output -f
mint run magia summon Assets_00002 -q 1 -s 2 -o Output -f
mint run magia summon Assets_00003 -q 1 -s 3 -o Output -f
mint run magia summon Assets_00004 -q 1 -s 4 -o Output -f
mint run magia summon Assets -q 9996 -s 5 -o Output -r data.sqlite
```

Assets_00001はトークンIDが1の画像を構成するのに必要なパーツのみを残してあるものとする。  
Assets_00002以降も同様だ。

Assetsには全てのパーツが入っていて通常通り抽選が行われる。

ただしこのやり方では、一部の重複する画像ファイルを管理することとなり、画像の修正などがある場合は注意が必要だ。
設定ファイルもコピーされているので設定が変更されるとその都度、コピーし直さなければならず面倒だ。

# 特別なトークン設定

これらの問題を解決するために`specials`という設定を行うことができる。

任意のトークンIDに対して制約を追加する機能なので[パーツの組み合わせの制約](パーツの組み合わせの制約)が無視されることはない。  
結果的に制約は強くなる方向性なので、逆に意図せずどのパーツも選ばれなくなることもあるので注意。

```yml
specials:
- index: 1
  dependencies:
  - layer: .*
    name: ^Simple
- index: 2
  dependencies:
  - layer: .*
    name: ^Angel
- index: 3
  dependencies:
  - layer: .*
    name: ^Hero
- index: 4
  dependencies:
  - layer: .*
    name: ^Devil
```

- `specials`に配列で列挙する。
  - index: 対象のトークンIDを指定する。
  - dependencies は組み合わせの制限を配列で列挙する。
    - layer は制限する対象のレイヤー。
    - name は抽選対象に残したいパーツ全てをマッチさせる正規表現。
      - [パーツの組み合わせの制約](パーツの組み合わせの制約)と定義の仕方は同等である。


[確定抽選枠機能](各パーツの当選確率の調整#確率に左右されない数量指定による確定抽選枠)との組み合わせは複雑になる上、意図して両方を使うケースも想定できないため非推奨。