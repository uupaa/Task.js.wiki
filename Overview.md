このエントリでは Task.js の使い方の概要について説明します。

# 基本的な使い方

以下が基本の形になります。

`new Task(...)` で待機を開始し、ユーザのタスクが完了するたびに、task.pass() または task.miss() を呼ぶと、待機終了で callback が呼ばれます。

```js
var taskName  = "タスク名";
var taskCount = 2; // 待ち合わせる数
var callback  = function(error, buffer) { // 待機終了時にコールバックする関数
  if (error) {
    // task.miss() が何度か呼ばれた。または task.exit() が1度呼ばれた
  } else {
    // task.pass() が何度か呼ばれた
  }
};

var task = new Task(taskName, taskCount, callback);

task.pass();
task.pass();
// task.miss();
```

- 上記の例では task.pass() を2回呼ぶと**待機成功**で待ち合わせが終了し、callback が呼ばれます
- 上記の例では task.miss() を1回呼ぶと**待機失敗**で待ち合わせが終了し、callback が呼ばれます
- callback(error, buffer) は、待機成功で null, 待機失敗で Error オブジェクトになります

Task.js の基礎はたったのこれだけです。  
ね? 簡単でしょう?

## もっと便利に使う

Task.js には便利な機能が沢山あります。

- 振り分ける - [task.done](./Task#taskprototypedone)
- もっと待つ - [task.extend](./Task#taskprototypeextend)
- 強制終了する - [task.exit](./Task#taskprototypeexit)
- ある程度の失敗を許す - [task.missable](./Task#taskprototypemissable)
- データを溜めて取り出す - [task.buffer](./Task#taskprototypebuffer), callback(, buffer)
- 待機状態のタスクをダンプする - [Task.dump](./Task#taskdump)

また、タスクには親子関係を持たせる事ができます。連結した使用方法は [Junction](./Junction) と呼ばれています。

