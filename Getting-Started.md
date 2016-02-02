## Honokaを使うには

 * [ダウンロードして使う](#download)
 * CDNから読み込む
 * [Bowerでインストールする](#bower)
 * [Ruby on Railsで使う](#ruby-on-rails)
 * [Hugoテーマとして使う](#hugo)


### Download

最新バージョンは [Releases](https://github.com/windyakin/Honoka/releases) からダウンロードすることができます。

配布しているzipファイルの内容物は以下のとおりです。``bootstrap.min.*``といったように，ファイル名に``min``がつくファイルは、改行やインデント・スペーシングをなくした(minifyされた)コードで、ユーザがウェブページを読み込む際の転送量を少なくすることができます。

通常はこの``bootstrap.min.*``を読み込んで使うことをおすすめします。

```
honoka/
├─ bootstrap.html
├─ css/
│   ├─ bootstrap.css
│   └─ bootstrap.min.css
├─ fonts/
│   ├─ glyphicons-halflings-regular.eot
│   ├─ glyphicons-halflings-regular.svg
│   ├─ glyphicons-halflings-regular.ttf
│   ├─ glyphicons-halflings-regular.woff
│   └─ glyphicons-halflings-regular.woff2
└─ js/
     ├─ bootstrap.js
     └─ bootstrap.min.js
```

#### 注意

Honoka で英字フォントとして指定しているフォント [Open Sans](https://www.google.com/fonts/specimen/Open+Sans) は Google Fonts を使ってウェブフォントとして読み込んでいます。インターネット接続がない環境ではフォントが読み込めず、表示結果が異なる可能性があります。


### CDN

Comming Soon...


### Bower

Honoka はフロントエンドパッケージマネージャの [Bower](http://bower.io/) に対応しています。

現行の最新バージョンをインストールするには以下のコマンドを実行してください(要cURL)。

```
bower install --save-dev $(node -e "$(curl -fsSL https://cdn.honokak.osaka/last.js)" windyakin Honoka)
```

もしcURLが入っていない環境の場合には、以下のコマンドの ``(version)`` の部分に [Relases](https://github.com/windyakin/Honoka/releases) から確認した最新のバージョン番号を指定し、実行してください。

```
bower install --save-dev Honoka#(version)
```


### Ruby on Rails

有志により Honoka の RubyGems が開発されています。Thanks! [Shota Iguchi](https://github.com/iguchi1124)

 * [honoka-rails](https://rubygems.org/gems/honoka-rails/) - RubyGems.org
 * [iguchi1124/honoka-rails](https://github.com/iguchi1124/honoka-rails) - GitHub
 * [Railsアプリに日本語も美しく表示できるBootstrapテーマ、Honokaを導入する方法 - Qiita](http://qiita.com/iguchi1124/items/7a2fe94d0897e217290d)


### Hugo

Honoka を使った [Hugo](https://gohugo.io/) 用ブログテーマが有志により開発されています。

 * [ota42y/honokichi](https://github.com/ota42y/honokichi) - GitHub
 * [Hugoのブログテーマを作った | おおたの物置](http://ota42y.com/blog/2015/07/29/blog_theme/)


## 基本的な使い方

Honoka は Bootstrap のテーマにしか過ぎません。そのため基本的な利用方法については、本家 [Bootstrap](http://getbootstrap.com/) とほぼ同様であり、もしあなたが既に Bootstrap  を使ったウェブサイトを製作しているのであれば、 Bootstrap のコードを Honoka に置き換えるだけで使用することができます。

またこれからページを制作する方については、各種 CSS 仕様およびコンポーネントなど Bootstrap 独自のコーディングルールは Bootstrap 公式や ネット上の有志による Bootstrap の解説などを参照してください。

### ドキュメント

 * [Getting Started](http://getbootstrap.com/getting-started/)
   * Bootstrapのはじめかた
 * [CSS](http://getbootstrap.com/css/)
   * グリッドシステムやBootstrapの基本的なCSSの設定について
 * [Components](http://getbootstrap.com/css/)
   * Bootstrapで使用できるコンポーネント
 * [JavaScript](http://getbootstrap.com/javascript/)
   * JavaScriptを使用したコンポーネント
 * [とほほのBootstrap入門](http://www.tohoho-web.com/ex/bootstrap.html)
   * 日本語で解説

