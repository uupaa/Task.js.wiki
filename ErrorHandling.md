このエントリでは、エラーハンドリングについて説明します。

Task はエラーハンドリングを行いません。エラーのハンドリングはユーザが行ってください。

エラーをキャッチしたら、[task.miss()](./Task#taskprototypemiss) を呼んでください。
[`task.done`](./Task#taskprototypedone)(error)` を使うと、待機失敗時に callback に渡される Errorオブジェクトを同時に設定できます。

```js
var task = new Task("", 1, function(error) {
    if (error) {
      console.log(error.message); // -> "O_o"
    }
  });

function foo(task) {
  try {
    throw new Error("O_o"); // 説明のために例外を発生させます
    task.pass();            // ここには到達しません
  } catch (error) {
    task.done(error);       // task.done() の内部で task.error = error; が行われます
  }
}

foo(task);
```