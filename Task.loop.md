## Task.loop

Task.loop(source:Object/Array, tick:Function, callback:Function/Task, options:Object = {}):Task は、source を受け取り、source の要素毎に tick(task:Task, key:String, source:Object/Array):void を呼び出します。  

key は `for (key in source) { ... }` ループの key と同じものです。

tick 関数の内部で task.pass() を呼ぶと、次の key を伴って tick 関数が再度呼ばれます。 

task.miss() を呼ぶとループを中断することができます。 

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

```js
var source = { a: 1, b: 2, c: 3 };

Task.loop(source, tick, callback)

function tick(task, key, source) {
    console.log("key:" + key + ", value:" + source[key]);
    task.pass();
}

function callback(err, buffer) {
    console.log(err ? "error" : "done");
}
```

```js
key:a, value:1
key:b, value:2
key:c, value:3
done
```

```js
var source = { a: 1, b: 2, c: 3 };

Task.loop(source, tick, callback)

function tick(task, key, source) {
    console.log("key:" + key + ", value:" + source[key]);
    key === "b" ? task.miss() : task.pass();
}

function callback(err, buffer) {
    console.log(err ? "error" : "done");
}
```

```js
key:a, value:1
key:b, value:2
error
```

