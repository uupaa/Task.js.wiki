Task.loop は、同期ループをできるだけ原型を保ったまま非同期ループに書き直すために作られました。

たとえば、このようなケースで Task.loop が生きてきます。

- 全ての処理が一本道の同期処理で api( api( api() ) ) のように書かれているケース
- 深い部分に存在する同期的なループを、とある都合で非同期的なループに変更する必要があるが、上から下まで全てが同期処理として設計されているため、そのままでは全て非同期的に書き直す必要がありそうなケース

## Task.loop

Task.loop(source:Object/Array, tick:Function, callback:Function/Task, options:Object = {}):Task は、Object.keys(source) が返す配列(`[key, ...]`)をもとにループし、tick(task:Task, key:String, source:Object/Array):void を順番に呼び出します。  

tick 関数の内部で task.pass() を実行すると、ループが進行します。  
task.miss() を実行するとループを中断することができます。 

```js
function Task_loop(source,    // @arg Object/Array: for loop and for-in loop data. [1, 2, 3], { a: 1, b: 2, c: 3 }
                   tick,      // @arg Function: tick callback function. tick(task:Task, key:String, source:Object/Array):void
                   callback,  // @arg Function/Junction: finished callback(err:Error, buffer:Array)
                   options) { // @arg Object(= {}): { arg, name, buffer }
                              //       options.arg    - Any(= null): task argument.
                              //       options.name   - String(= "Task.loop"): junction task name.
                              //       options.buffer - Array(= []): shared buffer.
                              // @ret Task: Junction
                              // @help: Task.loop
    var keys = Object.keys(source);
    var taskRoute = new Array(keys.length + 1).join("_").split("").join(">"); // "_>_>_ ..."
    var taskMap = {
            "_": function(task, arg, groupIndex) {
                tick(task, keys[groupIndex], source);
            }
        };

    options = options || {};
    options["name"] = options["name"] || "Task.loop";

    return Task_run(taskRoute, taskMap, callback, options);
}
```

### Object をループする

```js
var source = { a: 1, b: 2, c: 3 };

function tick1(task, key, source) { // 待機成功で終了するtick関数
    console.log("key:" + key + ", value:" + source[key]);
    task.pass();
}
function tick2(task, key, source) { // key === "b" なら待機失敗で終了するtick関数
    console.log("key:" + key + ", value:" + source[key]);
    key === "b" ? task.miss() : task.pass();
}

function callback(err, buffer) {
    console.log(err ? "error" : "success");
}
```

```js
// 待機成功で終了
Task.loop(source, tick1, callback);

> key:a, value:1
> key:b, value:2
> key:c, value:3
> success
```

```js
// 待機失敗で終了
Task.loop(source, tick2, callback);

> key:a, value:1
> key:b, value:2
> error
```

### 配列をループする

```js
var source = [ "x", "y", "z" ];

function tick1(task, key, source) { // 待機成功で終了するtick関数
    console.log("key:" + key + ", value:" + source[key]);
    task.pass();
}
function tick2(task, key, source) { // key === "1" なら待機失敗で終了するtick関数
    console.log("key:" + key + ", value:" + source[key]);
    key === "1" ? task.miss() : task.pass();
}

function callback(err, buffer) {
    console.log(err ? "error" : "success");
}
```

```js
// 待機成功で終了
Task.loop(source, tick1, callback);

> key:0, value:x
> key:1, value:y
> key:2, valye:z
> success
```

```js
// 待機失敗で終了
Task.loop(source, tick2, callback);

> key:0, value:x
> key:1, value:y
> error
```
