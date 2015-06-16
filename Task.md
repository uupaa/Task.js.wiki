# API

Task オブジェクトは WebModule 名前空間に配置されています。  
利用時は `window.WebModule.Task.xxx` と記述してください。

```js
Task["prototype"] = {
    "constructor":  Task,           // new Task(tackCount:Integer, callback:Function|Task = null, options:Object = {})
    // --- buffer accessor ---
    "pop":          Task_pop,       // Task#pop():Any|undefined
    "push":         Task_push,      // Task#push(value:Any):this
    "shift":        Task_shift,     // Task#shift():Any|undefined
    "unshift":      Task_unshift,   // Task#unshift(value:Any):this
    "set":          Task_set,       // Task#set(key:String, value:Any):this
    // --- flow state ---
    "done":         Task_done,      // Task#done(err:Error|null):this
    "pass":         Task_pass,      // Task#pass():this
    "miss":         Task_miss,      // Task#miss():this
    "exit":         Task_exit,      // Task#exit():this
    // --- closure function ---
    "passfn":       Task_passfn,    // Task#passfn():TaskPassClosureFunction
    "missfn":       Task_missfn,    // Task#missfn():TaskMissClosureFunction
    // --- utility ---
    "state":        Task_state,     // Task#state():String
    "buffer":       Task_buffer,    // Task#buffer():Array|null
    "extend":       Task_extend,    // Task#extend(count:Integer):this
    "message":      Task_message,   // Task#message(message:Error|String):this
    "missable":     Task_missable,  // Task#missable(count:Integer):this
    "isFinished":   Task_isFinished // Task#isFinished():Boolean
};
Task["dump"]      = Task_dump;      // Task.dump(filter:String = ""):Object
Task["clear"]     = Task_clear;     // Task.clear():void
Task["drop"]      = Task_clear;     // [DEPRECATED] Task.drop():void
Task["flatten"]   = Task_flatten;   // Task.flatten(source:Array):Array
Task["arraynize"] = Task_arraynize; // Task.arraynize(source:Array):Array
Task["objectize"] = Task_objectize; // Task.objectize(source:Array):Object

// --- task runner ---
Task["run"]       = Task_run;       // Task.run(taskPlan:String,
                                    //          taskMap:TaskMapObject|TaskMapArray,
                                    //          callback:Function|Task = null,
                                    //          options:Object = {}):Task
Task["loop"]      = Task_loop;      // Task.loop(source:Object|Array,
                                    //           tick:Function,
                                    //           callback:Function|Task = null,
                                    //           options:Object = {}):Task
```


## new Task

var task = new Task(taskCount:Integer, callback:Function/Junction, options) は、[task.pass](#Task.prototype.pass) が taskCount 以上呼ばれるまで待機し、待機終了で callback を呼びます。

[task.miss](#Task.prototype.miss) を呼ぶと、待機失敗で callback を呼びます。

callback(err:Error, buffer:Array) の err には待機成功で null が、失敗で Errorオブジェクトが格納されています。  
[task.push](#Task.prototype.push) や [task.set](#Task.prototype.set) で設定した値が buffer に格納されています。

| options | type | 初期値 | 機能 |
|-------------|------|-----|-------|
| options.tick | Function | null | [task.pass](#Task.prototype.pass), [task.miss](#Task.prototype.miss) が呼ばれる度にコールバックする関数を指定します |
| options.name | String | "anonymous" | タスク名を指定します。タスク名を指定すると、 [Task.dump](#Task.dump) で絞込ができるようになります |
| options.buffer | Array | `[]` | [task.push](#Task.prototype.push), [task.set](#Task.prototype.set) の値を格納するバッファを指定します。<br /> callback の第二引数からもアクセスできます |

```js
function Task(taskCount, // @arg Integer: task count, value from 1.
              callback,  // @arg Function/Junction: callback(err:Error, buffer:Array)
              options) { // @arg Object(= {}): { tick, name, buffer }
                         //        options.tick   - Function(= null): tick(taskName) callback.
                         //        options.name   - String(= "anonymous"): task name.
                         //        options.buffer - Array(= []): buffer.
                         // @desc: Counter based task executor.
                         // @help: Task
    options = options || {};

    var junction = callback instanceof Task;
    var tick     = options["tick"]   || null;
    var name     = options["name"]   || "anonymous";
    var buffer   = options["buffer"] || (junction ? callback["buffer"]() : []); // Junction -> Buffer share

    this._taskName = name + "@" + (++_taskCounter); // String: "task@1"
    this._ = {
        tick:           tick,       // Function:
        buffer:         buffer,     // Array:
        callback:       callback,   // Function/Junction: finished callback.
        junction:       junction,   // Boolean: callback is Junction.
        taskCount:      taskCount,  // Number:
        missableCount:  0,          // Integer: number of missable count.
        passedCount:    0,          // Integer: Task#pass() called count.
        missedCount:    0,          // Integer: Task#miss() called count.
        message:        "Error: " + this._taskName,
                                    // String: new Error(message)
        state:          ""          // String: current state. ""(progress), "pass", "miss", "exit"
    };
    _taskInstances[this._taskName] = this; // register task instance.
    if (!taskCount) {
        _update(this, "init");
    }
}
```

<a name="Task.prototype.push">
## Task.prototype.push

Task#push(value:Any):this は、buffer に buffer.push(value) を行います。

```js
function Task_push(value) { // @arg Any:
                            // @ret this:
                            // @help: Task.push
    if (this._.buffer) {
        this._.buffer.push(value);
    }
    return this;
}
```

<a name="Task.prototype.set">
## Task.prototype.set

Task#set(key:String, value:Any):this は、buffer に buffer[key] = value を行います。

```js
function Task_set(key,     // @arg String:
                  value) { // @arg Any:
                           // @ret this:
                           // @help: Task.set
    if (this._.buffer) {
        this._.buffer[key] = value;
    }
    return this;
}
```

## Task.prototype.done

Task#done(err:Error/null):this は、err が Error オブジェクトなら task.message(err.message).miss() として機能し、それ以外の場合は、task.pass() として機能します。

```js
function Task_done(err) { // @arg Error/null:
                          // @return this:
                          // @desc:  err is call Task#message(err.message).miss()
                          //        !err is call Task#pass()
                          // @help: Task#done
    var miss = err instanceof Error;

    if (miss) {
        this["message"](err["message"]);
    }
    return miss ? this["miss"]()
                : this["pass"]();
}
```

<a name="Task.prototype.pass">
## Task.prototype.pass

Task#pass():this は、待機成功数を +1 します。待機成功数 が taskCount 以上になると、待機成功で終了し callback を呼びます。

```js
function Task_pass() { // @ret this:
                       // @desc: pass a user task.
                       // @help: Task#pass
    if (this._.tick) {
        this._.tick(this._taskName); // tick callback(taskName)
    }
    return _update(this, "pass");
}
```

<a name="Task.prototype.miss">
## Task.prototype.miss

Task#miss():this は、待機失敗数を +1 します。待機失敗数 が missable 以上になると、待機失敗で終了し callback を呼びます。

```js
function Task_miss() { // @ret this:
                       // @desc: miss a user task.
                       // @help: Task#miss
    if (this._.tick) {
        this._.tick(this._taskName); // tick callback(taskName)
    }
    return _update(this, "miss");
}
```

<a name="Task.prototype.exit">
## Task.prototype.exit

Task#exit():this は、待機失敗で強制終了し callback を呼びます。

```js
function Task_exit() { // @ret this:
                       // @desc: exit the Task.
                       // @help: Task#eixt
    return _update(this, "exit");
}
```

<a name="Task.prototype.buffer">
## Task.prototype.buffer

Task#buffer():Array/null は、Task 内部バッファの配列を返します。  
待機が終了し Task#isFinished が true を返す状態(GC実行後)では null を返します。

```js
function Task_buffer() { // @ret Array/null: task finished is null.
                         // @help: Task#Buffer
    return this._.buffer;
}
```


<a name="Task.prototype.extend">
## Task.prototype.extend

Task#extend(count:Integer):this は、taskCount を動的に追加します。

```js
function Task_extend(count) { // @arg Integer: task count
                              // @ret this:
                              // @help: Task#extend
                              // @desc: extend task count.
    this._.taskCount += count;
    return this;
}
```

<a name="Task.prototype.message">
## Task.prototype.message

Task#message(message:Error/String):this には、待機失敗時の Error オブジェクトの文字列を指定します。  
Error オブジェクトを渡すと、message.message を文字列として取り出し設定します。

```js
function Task_message(message) { // @arg Error/String: message.
                                 // @ret this:
                                 // @desc: set message
                                 // @help: Task#message
    this._.message = message["message"] || message;
    return this;
}
```

<a name="Task.prototype.missable">
## Task.prototype.missable

Task#missable(count:Integer):this は、失敗可能な数を追加します。  
missable のデフォルト値は 0 です。つまり、一度でも [task.miss](#Task.prototype.miss) を呼ぶと待機状態が解除され、待機失敗で終了します。

```js
function Task_missable(count) { // @arg Integer: missable count
                                // @ret this:
                                // @help: Task#missable
                                // @desc: extend missable count.
    this._.missableCount += count;
    return this;
}
```

<a name="Task.prototype.state">
## Task.prototype.state

Task#state():String は、現在の状態を文字列で返します。

| Task#state() | Task#isFinished() | 状態    |
|--------------|-------------------|---------|
| ""           | flase             | 待機中  |
| "pass"       | true              | 待機成功で終了 |
| "miss"       | true              | 待機失敗で終了 |
| "exit"       | true              | 待機失敗で終了 |

```js
function Task_state() { // @ret String: task state "" / "pass" / "miss" / "exit"
                        // @help: Task#state
                        // @desc: get state
    return this._.state;
}
```

<a name="Task.prototype.isFinished">
## Task.prototype.isFinished

Task#isFinished():Boolean は、待機終了状態で true を返します。  
待機中は false になり、待機終了(成功、失敗)で true になります。

```js
function Task_isFinished() { // @ret Boolean: true is finished
                             // @help: Task#isFinished
    return this._.state !== "";
}
```

<a name="Task.dump">
## Task.dump

Task.dump(filter:String = ""):Object は、実行中の Task の一覧のスナップショットをダンプします。  
filter を指定するとタスク名で情報を絞り込みます。

この関数はデバッグ用です。通常時は呼び出す必要はありません。

```js
function Task_dump(filter) { // @arg String(= ""): task name filter.
                             // @ret Object: task info snap shot.
                             // @help: Task.dump
                             // @desc: dump snapshot.
    var rv = {};

    for (var taskName in _taskInstances) {
        if ( !filter || filter === taskName.split("@")[0] ) {
            var _ = _taskInstances[taskName]._;

            rv[taskName] = {
                "junction":     _.junction,
                "taskCount":    _.taskCount,
                "missableCount":_.missableCount,
                "passedCount":  _.passedCount,
                "missedCount":  _.missedCount,
                "state":        _.state
            };
        }
    }
    return JSON.parse( JSON.stringify(rv) ); // dead copy
}
```

<a name="Task.drop">
## Task.drop

Task.drop():void は、スナップショットを生成するための情報を削除します。  
この関数はデバッグ用です。通常時は呼び出す必要はありません。

```js
function Task_drop() { // @help: Task.drop
                       // @desc: drop snapshot.
    _taskInstances = {}; // [!] GC
    _taskCounter   = 0;  // [!] reset counter
}
```

<a name="Task.flatten">
## Task.flatten

Task.flatten(source:Array):Array は、source に配列の次元数を1つ下げた新しい配列を返します。

3次元の配列を、新しい2次元の配列に展開し、2次元の配列を、新しい1次元の配列に展開します。

```js
function Task_flatten(source) { // @arg Array:
                                // @ret Array:
                                // @help: Task#flatten
    return Array.prototype.concat.apply([], source);
}
```

```js
var buffer = [0, 3, [2, 4, [5, 7]]]; // 3次元配列を含む配列
buffer.one = 1;
buffer.two = 2;

// 2次元配列が1次元配列に、3次元配列が2次元配列になります
console.log( JSON.stringify(Task.flatten(buffer), null, 2) );
[
  0,
  3,
  2,
  4,
  [
    5,
    7
  ]
]

// 3次元配列を2回処理すると、フラットな1次元配列になります
console.log( JSON.stringify( Task.flatten( Task.flatten(buffer) ), null, 2) );

[
  0,
  3,
  2,
  4,
  5,
  7
]
```

<a name="Task.arraynize">
## Task.arraynize

Task.arraynize(source:Array):Array は、source に指定された配列の値を新しい配列にコピーして返します。  
配列が数値の添字以外の値を持っていた場合は、それらの値をコピーしません。

```js
function Task_arraynize(source) { // @arg Array:
                                  // @ret Array:
                                  // @help: Task#arraynize
    return Array.prototype.slice.call(source);
}
```

```js
var buffer = [0, 3];
buffer.one = 1;
buffer.two = 2;

console.log( JSON.stringify(Task.arraynize(buffer), null, 2) );

[
  0,
  3
]
```


<a name="Task.objectize">
## Task.objectize

Task.objectize(source:Array):Object は、source に指定された配列の値を新しいオブジェクトにコピーして返します。  
配列が数値の添字以外の値を持っていた場合は、それらの値をコピーします。

```js
function Task_objectize(source) { // @arg Array:
                                  // @ret Object:
                                  // @help: Task#objectize
    return Object.keys(source).reduce(function(result, key) {
        result[key] = source[key];
        return result;
    }, {});
}
```

```js
var buffer = [0, 3];
buffer.one = 1;
buffer.two = 2;

console.log( JSON.stringify(Task.objectize(buffer), null, 2) );

{
  "0": 0,
  "1": 3,
  "one": 1,
  "two": 2
}
```

<a name="Task.run">
## Task.run

Task.run(taskRoute:String, taskMap:TaskMapObject/TaskMapArray, options:Object = {}):Task は、
taskRoute に指定されたユーザタスク名をパースし、taskMap に指定されたユーザタスクを実行します。

[Task.run][] を参照してください。


```js
function Task_run(taskRoute, // @arg String: route setting. "a > b + c > d"
                  taskMap,   // @arg TaskMapObject/TaskMapArray: { a:fn, b:fn, c:fn, d:fn }, [fn, ...]
                             //             fn(task:Task, arg:Any, groupIndex:Integer):void
                  callback,  // @arg Function/Junction: finished callback. callback(err:Error, buffer:Array)
                  options) { // @arg Object(= {}): { arg, name, buffer }
                             //       options.arg    - Any(= null): task argument.
                             //       options.name   - String(= "Task.run"): junction task name.
                             //       options.buffer - Array(= []): shared buffer.
                             // @ret Task: Junction
                             // @help: Task.run
    options = options || {};

    var arg    = options["arg"]    || null;
    var name   = options["name"]   || "Task.run";
    var buffer = options["buffer"] || (callback instanceof Task ? callback["buffer"]() : []); // Junction -> Buffer share
    var line   = null;

    // parse("a > b + c > d") -> [  ["a"],   ["b", "c"],    ["d"]   ]
    //                               ~~~      ~~~  ~~~       ~~~      <--- 4 user tasks
    //                              ~~~~~    ~~~~~~~~~~     ~~~~~     <--- 3 user task groups
    //                           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ <--- line (serialized task group)
    if (taskRoute) {
        line = JSON.parse("[[" +  taskRoute.replace(/\+/g, ",").               // "a > b , c > d"
                                            replace(/>/g, "],[").              // "a ],[ b , c ],[ d"
                                            replace(/(\w+)/g, '"$1"') + "]]"); // '"a" ],[ "b" , "c" ],[ "d"'
    } else {
        line = JSON.parse('[["' + Object.keys(taskMap).join('"],["') + '"]]');
    }

//{@assert
    if (line.length > 1000) {
        throw new TypeError("Too many user tasks. Task.run(taskRoute)");
    }
    if ( !_validateTaskMap(line, taskMap) ) {
        throw new TypeError("Invalid user task. Task.run(taskRoute, taskMap)");
    }
//}@assert

    var junction = new Task(line.length, callback, { "name": name, "buffer": buffer });
    var param = { junction: junction, line: line, groupIndex: 0, taskMap: taskMap, arg: arg };

    _nextGroup(param);
    return junction;
}
```


<a name="Task.loop">
## Task.loop

Task.loop(object:String, taskMap:TaskMapObject/TaskMapArray, options:Object = {}):Task は、
taskRoute に指定されたユーザタスク名をパースし、taskMap に指定されたユーザタスクを実行します。

[Task.loop][] を参照してください。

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


[Task.run]: https://github.com/uupaa/Task.js/wiki/Task.run
[Task.loop]: https://github.com/uupaa/Task.js/wiki/Task.loop