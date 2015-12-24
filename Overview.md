このエントリでは Task.js の使い方の概要について説明します。

# 基本的な使い方

以下が基本の形になります。

`new Task(...)` で待機を開始し、ユーザのタスクが完了するたびに、task.pass() または task.miss() を呼ぶと、待機終了で callback が呼ばれます。

```js
var taskName  = "処理内容の説明";
var taskCount = 2; // 待ち合わせるユーザタスクの数
var callback  = function(error, buffer) { // 待機終了時にコールバックする関数
  if (error) {
    // task.miss() が呼ばれるか、task.exit() で強制終了するとここに来ます
  } else {
    // task.pass() が何度か呼ばれるとここに来ます
  }
};

var task = new Task(taskName, taskCount, callback); // 待機を開始します

setTimeout(function userTask1() { task.pass(); }, 1000); // ユーザタスク1が成功しました
setTimeout(function userTask1() { task.pass(); }, 1000); // ユーザタスク2が成功しました
setTimeout(function watchDog() { task.miss(); }, 2000); // ユーザタスク1と2がタイムアウトで失敗しました
```

- 上記の例では task.pass() を2回呼ぶと**待機成功**で待ち合わせが終了し、callback が呼ばれます
- 上記の例では task.miss() を1回呼ぶと**待機失敗**で待ち合わせが終了し、callback が呼ばれます
- callback(error, buffer) は、待機成功で null, 待機失敗で Error オブジェクトになります

Task.js の基本はこれだけです。とても簡単です。

## もっと便利に使う

Task.js には便利な機能が沢山あります。

- 振り分ける - [task.done](./Task#taskprototypedone)
- もっと待つ - [task.extend](./Task#taskprototypeextend)
- 強制終了する - [task.exit](./Task#taskprototypeexit)
- ある程度の失敗を許す - [task.missable](./Task#taskprototypemissable)
- データを溜めて取り出す - [task.buffer](./Task#taskprototypebuffer), callback(, buffer)
- 待機状態のタスクをダンプする - [Task.dump](./Task#taskdump)

## 階層構造を定義できます

タスクどうしを連結し、階層構造を持たせる事が可能です。

上下(親子)関係は [Junction](./Junction) で定義し、前後関係は [TaskMap](./TaskMap) で定義できます。またこれらを組み合わせてより複雑な連結式を構築できます。

```js
// 🍜セット = ラーメン + チャーハン + 餃子 を作ります
 
var recipe = {
    "麺ゆでる": function(task) { log("麺を茹でた");    task.pass(); },
    "盛り付け": function(task) { log("器に盛りつけた"); task.pass(); },
    "餃子":     function(task) { log("餃子焼いた");    task.pass(); },
    "炒飯":     function(task) { log("炒飯作った");    task.pass(); },
};

var order = new Task("🍜セットのオーダー入りました", 2, function(error) {
    // (麺ゆでる > 盛り付け) + (餃子 + 炒飯) が終わったら、お客様に出します
    log("😃 お待たせしました、🍜セットです");
});

TaskMap("ラーメン作る",   "麺ゆでる > 盛り付け", recipe, order); // 麺ゆでる を実行後に 盛り付け を実行しラーメンを作る
TaskMap("餃子と炒飯作る", "餃子 + 炒飯",        recipe, order); // 餃子 と 炒飯 を並列に調理する
```