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

### for in Object (success)

```js
var source = { a: 1, b: 2, c: 3 };

Task.loop(source, tick, callback)

function tick(task, key, source) {
    console.log("key:" + key + ", value:" + source[key]);
    task.pass();
}

function callback(err, buffer) {
    console.log(err ? "error" : "success");
}
```

```js
key:a, value:1
key:b, value:2
key:c, value:3
success
```

### for in Object (error stop)

```js
var source = { a: 1, b: 2, c: 3 };

Task.loop(source, tick, callback)

function tick(task, key, source) {
    console.log("key:" + key + ", value:" + source[key]);
    key === "b" ? task.miss() : task.pass();
}

function callback(err, buffer) {
    console.log(err ? "error" : "success");
}
```

```js
key:a, value:1
key:b, value:2
error
```

### for in array (success)

```js
var source = [ "x", "y", "z" ];

Task.loop(source, tick, callback)

function tick(task, key, source) {
    console.log("key:" + key + ", value:" + source[key]);
    task.pass();
}

function callback(err, buffer) {
    console.log(err ? "error" : "success");
}
```

```js
key:0, value:x
key:1, value:y
key:2, valye:z
success
```

## HOW TO USE Task.loop 

Task.loop は、同期ループを非同期ループに書き直すために作られました。

たとえば、このようなケースで Task.loop が生きてきます。

- 全ての処理が一本道の同期処理で api( api( api() ) ) のように書かれている
- 深い部分の同期ループを、非同期ループに変更する必要があるが、上から下まで全てを非同期に変換するのは大変つらい
- Promises を使って書き直すとなると、コードの構造から大きく変える必要がある

<style>
.flexbox {
    width: 100%;
    display: -webkit-box;
    display: -moz-box;
    display: -ms-box;
    display: -o-box;
    display: flexbox;
}
.flexbox>pre.code:nth-child(1) {
    min-width: 50%;
}
.flexbox>pre.code:nth-child(2) {
    min-width: 50%;
}
</style>


```js
// 元のコード(同期ループ)
    var object = { a: 1, b: 2, c: 3, d: 4 };

    fn1();
    console.log("ok");

    function fn1(object) {
        fn2(object);

        function fn2(object) {
            fn3(object);
        }
        function fn3(object) {
            for (var key in object) {
                fn4(key, object[key]);
            }
        }
        function fn4(key, value) {
            console.log(key, value);
        }
    }
```



```js
// Task.loop を使ったコード(同期ループ → 非同期同期ループ に書き換え)
    var object = { a: 1, b: 2, c: 3, d: 4 };
+   var junction = new Task(1, function() {
+           console.log("ok");
+       });

    fn1();
-   console.log("ok");

M   function fn1(object, junction) {
M       fn2(object, junction);

M       function fn2(object, junction) {
M           fn3(object, junction);
        }
M       function fn3(object, junction) {
-           for (var key in object) {
-               fn4(key, object[key]);
-           }
+           Task.loop(object, function tick(task, key, object) { 
+               fn4(key, object[key], task);
+           }, junction);
        }
M       function fn4(key, value, task) {
            console.log(key, value);
+           task.pass();
        }
    }
```





