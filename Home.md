Task.js は、沢山の非同期/同期処理を直列/並列に動かすことができます。非同期プログラミングまわりのコード量を減らしスッキリさせる事ができます。

```js
var task = new Task("🍚を炊きながら🐟を焼きます", 2, function() {
        console.log("😃ごはんですよーー");
    });

setTimeout(function() {
    task.pass(); // 🍚が炊けました
}, 60);

setTimeout(function() {
    task.pass(); // 🐟が焼けました
}, 15);
```

```js
function loadPosterImage(urls, callback) {
  function loadImage(url, task) {
    var image = new Image();
    image.onload = function() { task.buffer.push(image); task.pass(); }
    image.onerror = function(error) { task.done(error); }
  }

  var task = new Task("LoadPosterImages", 2, callback);

  urls.forEach(function(url) {
    loadImage(url, task);
  });
}
```



Task は、終了条件が成立すると関数をコールバックします。

- 先行する処理が終了するのを待ってから、次の処理を実行したい
- 幾つかの処理を並行に実行して、それら全てが終了してから次の処理を実行した

といった、ありがちな処理を簡単に記述できます。


# JavaScript は非同期処理の塊

JavaScript は非同期処理の塊です。

シングルスレッドを基本とする JavaScript においては、その場で完結しない処理は全て非同期プログラミングとして処理する必要があります。

非同期プログラミングを要求する API には、XMLHttpRequest, window.onload, DOMContentLoaded, setTimeout, postMessage, addEventListener などがあります。

## 複数の非同期 API を繋ぐ仕組みが必要

料理は非同期処理の塊です。  
「玉ねぎをレンジで柔らかくしている間に、豚バラ肉に軽く焦げ目をつけ、ジャガイモの皮をむき、人参を一口大の大きさにし、下ごしらえが終わったものから鍋に入れ、途中でカレールーを入れる」

JavaScript プログラミングも同様に「非同期 API を並列に走らせながら、すきま時間で何かを行い、それらの準備が整ってから次の工程に進む」といったシチュエーションが沢山登場します。

ただ、残念ながら JavaScript には沢山の非同期処理を待ち合わせるための仕組みがありません(ES5 にはありませんでした)。
ライブラリの助けを借りずに待ち合わせを実装しようとすると、コードが複雑になりがちで、なんとかする必要がありました。 

# Task.js は非同期処理を支援する優れたイディオム

このような非同期処理を支援するイディオムには Deferred, async/await, ES6 Promises などがあり、
Task.js もこのカテゴリの問題を解決するためのライブラリの1つです。

以下のような特徴をもっています

- 環境に依存するコードや複雑なトリックに依存しない作りになっています
    - ブラウザのサポート状況に悩まされずどこでも動作します
- コードが短く高速に動作します
- とてもシンプルな構造です。プログラミングに慣れていない人でも理解できます
- デバッグフレンドリーです
    - どの非同期処理で停止しているのか原因を素早く特定できます([Task.dump](./Task#task-dump)
- 処理の流れをコードの塊ではなく[文字列で記述できる](./TaskMap#taskmap)ため、仕様変更に耐えられます
    - アニメーションの順番が変更されてもすぐに対応できます
    - 待ち合わせの順番を変えるために、コードをガバっと変更する必要はなくなります


Task.js を導入すると、これまで以上にロジックのコーディングに集中する事ができます。






こちらの [スライド](http://uupaa.github.io/Task.js/slide/) をご覧ください。

