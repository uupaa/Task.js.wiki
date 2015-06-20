# API

Task オブジェクトは WebModule 名前空間に配置されています。  
利用時は `window.WebModule.Task.xxx` と記述してください。

```js
Task["prototype"] = Object.create(Task, {
    "constructor":  { "value": Task      }, // new Task(taskName:String, taskCount:UINT16, callback:Function|Task = null, tick:Function = null):Task
    // --- flow state ---
    "done":         { "value": Task_done }, // Task#done(err:Error|null):void
    "pass":         { "value": Task_pass }, // Task#pass():void
    "miss":         { "value": Task_miss }, // Task#miss():void
    "exit":         { "value": Task_exit }, // Task#exit():void
    // --- accessor ---
    "name":         { "get": function()  { ... } }, // Task#name:String
    "error":        { "set": function(v) { ... } }, // Task#error:Error
    "state":        { "get": function()  { ... } }, // Task#state:String - ""(in progress), "pass", "miss", "exit"
    "buffer":       { "get": function()  { ... },   // Task#buffer:Array|Any
                      "set": function(v) { ... } },
    "extend":       { "set": function(v) { ... } }, // Task#extend:UINT16
    "missable":     { "set": function(v) { ... } }, // Task#missable:UINT16
    "finished":     { "get": function()  { ... } }, // Task#finished:Boolean
    // --- closure function ---
    "passfn":       { "get": function()  { ... } }, // Task#passfn:TaskPassClosureFunction
    "missfn":       { "get": function()  { ... } }, // Task#missfn:TaskMissClosureFunction
});
Task["dump"] = function() { ... }; // Task.dump():TaskSnapShotSet
Task["drop"] = function() { ... }; // Task.drop():void
```


## new Task

`new Task(taskName:String, taskCount:UINT16, callback:Function|Task = null, tick:Function = null)` は、合流ポイントを作成し、[task.pass](#taskprototypepass) が taskCount 回数以上呼ばれるまで待機します。  
待機終了で callback を呼びます。[task.miss](#taskprototypemiss) が1度呼ばれると、待機失敗で callback を呼びます。

- taskName にはタスク名を指定します。制限は特にありません
- taskCount には 0 以上の数値を指定します。65535以上の値は指定できません
- callback には callback(error:Error, buffer:Any):void の形でコールバックされる関数を指定します
  - error には待機成功で null が、失敗で Errorオブジェクトが格納されています
  - buffer には [task.buffer](#taskprototypebuffer) が渡されます
- tick(task:Task):void を指定すると [task.pass](#taskprototypepass) または [task.miss](#taskprototypemiss) が呼ばれる度にコールバックを行います


## Task.prototype.done

Task#done(error:Error|null):void は task.pass() または task.miss() として機能します。

error が指定され Error オブジェクトなら `task.error = error; task.miss()` として機能します。該当しない場合は、task.pass() として機能します。

task.done を使うと、以下のようなコードがよりスッキリと記述できます。

```js
// before:
function foo(error) {
    if (error) {
        task.error = error;
        task.miss();
    } else {
        task.pass();
    }
}

// after:
function foo(error) {
    task.done(error);
}
```


## Task.prototype.pass

Task#pass():void は、待機成功数を +1 します。待機成功数 が [taskCount](#new-task) 以上になると、待機成功で終了し callback を呼びます。

## Task.prototype.miss

Task#miss():void は、待機失敗数を +1 します。待機失敗数 が [missable](#taskprototypemissable) 以上になると、待機失敗で終了し callback を呼びます。


## Task.prototype.exit

Task#exit():void は、待機失敗で強制終了し callback を呼びます。

このメソッドは [missable](#taskprototypemissable) を値を無視して、待機失敗で強制終了させます。

```js
var task = new Task("too many tasks", 100, function(error, buffer) {
        console.log(error.message); // "exit"
    });

task.missable(100);

task.exit(); // 強制終了 -> callback(new Error("exit"))
```


## Task.prototype.name

Task#name:String は [taskName](#new-task) を返します。

```js
var task = new Task("MyTaskName");

console.log(task.name); // "MyTaskName";
```

## Task.prototype.error

Task#error:Error は 失敗理由の設定と取得ができます。

Task#error のデフォルト値は null です。


```js
var task = new Task("", 1, function(error) {
        console.log(error.message); // "?"
    });

task.error = new Error("?");

console.log( taks.error.message ); // "?"

task.miss(); // 待機失敗で終了
```

## Task.prototype.state

Task#state:String は、現在の待ち合わせ状態を返します。  
返される文字列は "", "pass", "miss", "exit" の 4種類です。

| Task#state   | Task#finished | 状態                |
|--------------|---------------|----------------------|
| ""           | flase         | 待機中(in progress)  |
| "pass"       | true          | 待機成功で終了 |
| "miss"       | true          | 待機失敗で終了 |
| "exit"       | true          | 待機失敗で終了 |

```js
var task1 = new Task("");
var task2 = new Task("");
var task3 = new Task("");
var task4 = new Task("");

task2.pass();
task3.miss();
task4.exit();

console.log( task1.state ); // ""
console.log( task2.state ); // "pass"
console.log( task3.state ); // "miss"
console.log( task4.state ); // "exit"
```

## Task.prototype.finished

Task#finished:Boolean は、待機終了状態で true を返します。[task.state](#taskprototypestate) を参照してください。

```js
var task = new Task("");

task.pass();

console.log( task.finished ); // true;
```

## Task.prototype.buffer

Task#buffer:Any は、バッファの設定と取得を行います。

`new Task` 直後は空の配列が設定されています。

待機終了後にアクセスすると空の配列を返します。

```js
var task = new Task("", 1, function(error, buffer) {
    console.log(buffer.join()); // "1,2,3"
});

task.buffer.push(1, 2, 3);
task.pass();
```

[Junction](./Junction) として連結している場合は、連結している Task と buffer を共有した状態になります。

[SharedBuffer](./SharedBuffer)を参照してください。

## Task.prototype.extend

Task#extend:UINT16 は、現在の [taskCount](#new-task) の値に、与えられたを追加します。

```js
var task = new Task("", 1);

task.extend = 2; // taskCount は 1 + 2 = 3 になります

task.pass();
task.pass();
task.pass();
```

task.extend は、次々にタスクが追加されるケースで使用します。

![](http://uupaa.github.io/Task.js/slide/assets/img/task.extend.png)


## Task.prototype.missable

Task#missable:UINT16 は、現在の missable の値(待機失敗可能数)に、与えられたを追加します。

missable のデフォルト値は0です。つまり初期状態では一度でも [task.miss](#taskprototypemiss) が呼ばれると、待機失敗で終了します。

```js
var task = new Task("", 1, function(error, buffer) {
        if (error) {
            console.log("待機失敗");
        } else {
            console.log("待機成功");
        }
    });

task.missable = 1; // missable は 0 + 1 = 1 になります

task.miss(); // missable が 1 なので、1度目の失敗は許容されます
task.pass(); // 待機成功で終了します
```

Task#missable を使うと **ある程度は失敗するかもしれない** 処理を簡単に記述できます。

- 例: CDN1 がだめなら CDN2 から画像をダウンロードする


## Task.prototype.passfn

Task#passfn:Function は task.pass.bind(task) の値を返します。

passfn の値を他の関数に渡す時に便利です

```js
var task = new Task("");

foo( task.passfn, task.missfn );

function foo(passfn, missfn) {
    passfn(); // 待機成功で終了します
}
```

## Task.prototype.missfn

Task#missfn:Function は task.miss.bind(task) の値を返します。


## Task.dump

Task.dump():TaskSnapShotSet は、現在待機状態にある Task のインスタンスの一覧(スナップショット)を返します。

この関数はデバッグ用です。この関数を使うと、どのタスクが待ち状態のままになっているか調べる事ができます。

```js
var task1 = new Task("");
var task2 = new Task("");


console.log( Task.dump() ); // { task1, task2 }
```

## Task.drop

Task.drop():void は、スナップショットを生成するための情報を削除します。

この関数はデバッグ用です。

```js
var task1 = new Task("");
var task2 = new Task("");

Task.drop();

console.log( Task.dump() ); // {}
```