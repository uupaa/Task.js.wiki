# TaskRunner.js

TaskRunner.js は https://github.com/uupaa/TaskRunner.js で公開されている JavaScript ライブラリです。  
Browser, WebWorkers, Node.js 環境で動作し、Closure Compiler で Minify した状態でも動作します。

TaskRunner.js を組み込むと、[`global.Task.run`](#Task.run) が追加されます。

[Task.run](#Task.run) は、 [Task][] の機能を組み合わせ、複数のタスク(関数)の待ち合わせや合流といった、ソースコードを読むだけでは把握しづらい複雑な動作を、見たままのシンプルな形で記述できるようにしたものです。

<a name="Task.run">
## Task.run

Task.run(taskRoute:String, taskMap:TaskMapObject/TaskMapArray, callback:Function/Junction,         options:Object = {}):Task は、 taskRoute に指定された文字列からタスクを呼び出す順番を決定した後に taskMap が持つタスクを呼び出し、全タスクの完了で callback を呼び出します。

taskRoute には、 `"task1 > task2 + task3 > 1000 > task4"` のようにタスク名を `>` と `+` 区切りで指定します。  
この文字列を元に、task1 〜 task4 を以下の順番で実行します。

1. task1 を実行します。
2. task1 が正常終了すると、task2 と task3 を同時に実行します。
3. task2 と task3 が正常終了すると 1000ms 待ちます。
4. 1000ms 経過後に、task4 を実行します。
5. task4 が正常終了すると、callback を呼び出します。

```js
function TaskRunner(taskRoute, // @arg String: route setting. "a > b + c > d"
                    taskMap,   // @arg TaskMapObject/TaskMapArray: { a:fn, b:fn, c:fn, d:fn }, [fn, ...]
                    callback,  // @arg Function/JunctionTaskInstance: callback(err:Error, buffer:Array, task:Task)
                    options) { // @arg Object(= {}): { args, prefix, buffer }
                               //       options.args - Object(= {}): task arguments.
                               //       options.prefix - String(= "Task.run"): junction task name.
                               //       options.buffer - Array(= []): shared buffer.
                               // @ret Task: root junction
                               // @help: Task.run

    // parse route("a > b + c > d") -> [["a"], ["b", "c"], ["d]]
    var groupArray = taskRoute ? _parse(taskRoute)
                               : JSON.parse('[["' + Object.keys(taskMap).join('"],["') + '"]]');

    options = options || {};
    var args   = options.args   || {};
    var buffer = options.buffer || [];
    var prefix = options.prefix || "Task.run";
    var junction = new Task(groupArray.length, callback, { "prefix": prefix, "buffer": buffer });

    return _proceed(junction, groupArray, taskMap, args, 0);
}
```

```js
var junction = Task.run("task_a > task_b + task_c > task_d", {
        task_a: function(task) { task.pass(); },
        task_b: function(task) { task.pass(); },
        task_c: function(task) { task.pass(); },
        task_d: function(task) { task.pass(); },
    }, function(err, buffer, junction) {
        if (err) {
            console.log("ng");
        } else {
            console.log("ok");
        }
    });
```

taskRoute を省略し、taskMap に配列を指定した場合は、配列の最初の要素から順番にタスクを実行します。  
これは、 Task.run("task1 > task2 > task3 > task4", ...) と同じ結果になります。

```js
var junction = Task.run("", [
        function task1(task) { task.pass(); },
        function task2(task) { task.pass(); },
        function task3(task) { task.pass(); },
        function task4(task) { task.pass(); },
    ], function(err, buffer, junction) {
        if (err) {
            console.log("ng");
        } else {
            console.log("ok");
        }
    });
```

## callback の引数
タスクの終了(または失敗)で、 callback(err:Error, buffer:Array, task:Task) を引数にコールバックします。

詳しくは、[Task][] を参照してください。

## タスクの成功と失敗

個々のタスクの第一引数には、[Task][] のインスタンスが渡されます。

タスクが成功したことを TaskRunner に通知するには、[task.pass()][] を、  
タスクの失敗を通知するには [task.miss()][] を使います。

## シリアルタスクとパラレルタスク

`>` で連結されたタスクを **シリアルタスク** 、`+` で連結されたタスクを **パラレルタスク** と呼びます。

TaskRunner では、これらの記号を使ってタスクの流れ(タスクルート)を記述していきます。

## タスク失敗による中断

タスクが途中で失敗した場合は、以下のようになります。開始済みのタスクは中断しません。

- `taskA > taskB` の taskA が失敗した場合は、後続の taskB は実行しません。  
- `taskC + taskD + taskE` の taskC が途中で失敗した場合でも、taskD と taskE は中断しません。  

## Task.run の中断

Task.run は `var junction = Task.run(...); ` のように、task(junction) を返します。

junction.miss() や junction.exit() とすることで、 Task.run で生成したタスクを終了できます。  
この場合、開始済みの個々のタスクは中断せず、先に callback が呼ばれます。

## shared buffer

階層構造化された Task や TaskRunner で１つの buffer を共有すると便利です。

以下は、サーバから 404.png を読み込み、読み込んだ結果を callback の第二引数 buffer(sharedBuffer) から、一括で取り出します。

ポイントは、 `{ buffer: sharedBuffer }` です。

```js
    var url = "http://example.com/404.png";
    var taskMap = {
            loader1: function(task) { var result = xhr.get(url); task.set("loader1", result); task.pass(); },
            loader2: function(task) { var result = xhr.get(url); task.set("loader2", result); task.pass(); },
            loader3: function(task) { var result = xhr.get(url); task.set("loader3", result); task.pass(); },
            loader4: function(task) { var result = xhr.get(url); task.set("loader4", result); task.pass(); },
            loader5: function(task) { var result = xhr.get(url); task.set("loader5", result); task.pass(); },
        };

    var taskRoute1 = "loader1 + loader2 > loader3";
    var taskRoute2 = "loader4 > loader5";
    var sharedBuffer = [];

    function callback(err, sharedBuffer, junction) {
        console.log( buffer.loader1 );
        console.log( buffer.loader2 );
        console.log( buffer.loader3 );
        console.log( buffer.loader4 );
        console.log( buffer.loader5 );
    }

    var junction = new Task(2, callback, { buffer: sharedBuffer });
                                         ////////////////////////
    Task.run(taskRoute1, taskMap, junction, { buffer: sharedBuffer });
                                            ////////////////////////
    Task.run(taskRoute2, taskMap, junction, { buffer: sharedBuffer });
                                            ////////////////////////
```

# タスクに引数を渡す

Task.run から起動されるタスクに引数を渡すには、options.args を使い以下のようにします。

```js
var args = { a: 1, b: 2, c : 3, d: 4 };
var junction = Task.run("task_a > task_b + task_c > task_d", {
        task_a: function(task, args) { console.log(args.a); task.pass(); },
                               ////                //////
        task_b: function(task, args) { console.log(args.b); task.pass(); },
        task_c: function(task, args) { console.log(args.c); task.pass(); },
        task_d: function(task, args) { console.log(args.d); task.pass(); },
    }, function(err, buffer, junction) {
        if (err) {
            console.log("ng");
        } else {
            console.log("ok");
        }
    }, { args: args });
       //////////////
```

# 関連情報

こちらも合わせてご覧ください

- [Task.run vs Task](More)


[Task.js]: https://github.com/uupaa/Task.js/wiki/Task
[Task]: https://github.com/uupaa/Task.js/wiki/Task
[task.pass()]: https://github.com/uupaa/Task.js/wiki/Task#wiki-taskprototypepass
[task.miss()]: https://github.com/uupaa/Task.js/wiki/Task#wiki-taskprototypemiss