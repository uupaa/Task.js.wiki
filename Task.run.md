# Task.run

[Task.run](#Task.run) は、 [Task][] の機能を組み合わせ、複数のタスク(関数)の待ち合わせや合流といった、ソースコードを読むだけでは把握しづらい複雑な動作を、見たままのシンプルな形で記述できるようにしたものです。

こちらの[スライド][] もご覧ください。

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
function Task_run(taskRoute, // @arg String: route setting. "a > b + c > d"
                  taskMap,   // @arg TaskMapObject/TaskMapArray: { a:fn, b:fn, c:fn, d:fn }, [fn, ...]
                  callback,  // @arg Function/Junction: callback(err:Error, buffer:Array)
                  options) { // @arg Object(= {}): { args, name, buffer }
                             //       options.args   - Object(= {}): task arguments.
                             //       options.name   - String(= "Task.run"): junction task name.
                             //       options.buffer - Array(= []): shared buffer.
                             // @ret Task: Junction
                             // @help: Task.run
    var line = null;

    // parse("a > b + c > d") -> [  ["a"],   ["b", "c"],    ["d"]   ]
    //                               ~~~      ~~~  ~~~       ~~~      <--- task  (4 tasks)
    //                              ~~~~~    ~~~~~~~~~~     ~~~~~     <--- group (3 groups)
    //                           ~~~~~~~~~~~-~~~~~~~~~~~~~~~~~~~~~~~~ <--- line (serialized task group)
    if (taskRoute) {
        line = JSON.parse("[[" + taskRoute.replace(/\+/g, ",").               // "a > b , c > d"
                                           replace(/>/g, "],[").              // "a ],[ b , c ],[ d"
                                           replace(/(\w+)/g, '"$1"') + "]]"); // '"a" ],[ "b" , "c" ],[ "d"'
    } else {
        line = JSON.parse('[["' + Object.keys(taskMap).join('"],["') + '"]]');
    }

//{@assert
    if ( !_validate(line, taskMap) ) {
        return callback( new TypeError("invalid Task.run(taskRoute)") );
    }
//}@assert

    options = options || {};

    var args   = options["args"]   || {};
    var name   = options["name"]   || "Task.run";
    var buffer = options["buffer"] || (callback instanceof Task ? callback["buffer"]() : []); // Junction -> Buffer share

    var junction = new Task(line.length, callback, { "name": name, "buffer": buffer });

    _nextGroup(junction, line, 0, taskMap, args);
    return junction;
}
```

```js
var junction = Task.run("task_a > task_b + task_c > task_d", {
        task_a: function(task) { task.pass(); },
        task_b: function(task) { task.pass(); },
        task_c: function(task) { task.pass(); },
        task_d: function(task) { task.pass(); },
    }, function(err, buffer) {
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
タスクの終了(または失敗)で、 callback(err:Error, buffer:Array) を引数にコールバックします。

詳しくは、[Task][] を参照してください。

## タスクの成功と失敗

個々のタスクの第一引数には、[Task][] のインスタンスが渡されます。

タスクが成功したことを通知するには、[task.pass()][] を、  
タスクの失敗を通知するには [task.miss()][] を使います。

## シリアルタスクとパラレルタスク

`>` で連結されたタスクを **シリアルタスク** 、`+` で連結されたタスクを **パラレルタスク** と呼びます。

Task.run では、これらの記号を使ってタスクの流れ(タスクルート)を記述していきます。

## タスク失敗による中断

タスクが途中で失敗した場合は、以下のようになります。開始済みのタスクは中断しません。

- `task_a > task_b` の task_a が失敗した場合は、後続の task_b は実行しません。  
- `task_c + task_d + task_e` の task_c が途中で失敗した場合でも、task_d と task_e は中断しません。  

## Task.run の中断

Task.run は Junction を返します。

junction.miss() や junction.exit() とすることで、 Task.run で生成したタスクを終了できます。  
この場合、開始済みの個々のタスクは中断せず、先に callback が呼ばれます。

## shared buffer

Junction で接続された Task や Task.run で生成した Task は buffer を共有します。

以下は、サーバから 404.png を読み込み、読み込んだ結果を callback の第二引数 buffer(sharedBuffer) から、一括で取り出します。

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

    function callback(err, buffer) { // sharedBuffer
        console.log( buffer.loader1 );
        console.log( buffer.loader2 );
        console.log( buffer.loader3 );
        console.log( buffer.loader4 );
        console.log( buffer.loader5 );
    }

    var junction = new Task(2, callback);

    Task.run(taskRoute1, taskMap, junction);
    Task.run(taskRoute2, taskMap, junction);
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
    }, function(err, buffer) {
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
[スライド]: http://uupaa.github.io/Task.js/slide/#/task.run-%E3%81%A8-junction