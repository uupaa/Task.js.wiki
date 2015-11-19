## Namespace

Task オブジェクトは、WebModule 名前空間以下に配置(`WebModule.Task`)されています。  

Task.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
Task オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。





## API

```js
Task["prototype"] = Object.create(Task, {
    "constructor":  { "value": Task      }, // new Task(taskName:String = "", taskCount:UINT16 = 1, callback:Function|Task = null, tick:Function = null):Task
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
    "passfn":       { "get": function()  { ... } }, // Task#passfn:Function
    "missfn":       { "get": function()  { ... } }, // Task#missfn:Function
    "donefn":       { "get": function()  { ... } }, // Task#donefn:Function

});
Task["dump"] = function() { ... }; // Task.dump():TaskSnapShotWeakSet
```


## new Task

`new Task(taskName:String = "", taskCount:UINT16 = 1, callback:Function|Task = null, tick:Function = null)` は合流ポイントを作成し [task.pass](#taskprototypepass) が taskCount 回数以上呼ばれるまで待機します。  
待機終了で callback を呼びます。[task.miss](#taskprototypemiss) が1度呼ばれると待機失敗で callback を呼びます。

- taskName にはタスク名を指定します。制限は特にありません
- taskCount には待ち合わせる数を 1 〜 65535 の範囲で指定します。0 は 1 とみなします
- callback には callback(error:Error, buffer:Any):void の形でコールバックされる関数を指定します
  - error には待機成功で null が、失敗で Errorオブジェクトが格納されています
  - buffer には [task.buffer](#taskprototypebuffer) が渡されます
- tick(task:Task):void を指定すると [task.pass](#taskprototypepass) または [task.miss](#taskprototypemiss) が呼ばれる度にコールバックを行います


## Task.prototype.done

Task#done(error:Error|null):void は task.pass() または task.miss() として機能します。

error が Error オブジェクトなら `task.error = error; task.miss()` として機能します。  
それ以外の場合は task.pass() として機能します。

エラーハンドリングを行うコードは task.done でスッキリと記述できます。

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

Task#pass():void は、待機成功数を +1 します。待機成功数 が [taskCount](#new-task) 以上になると、待機成功で終了し callback(null, task.buffer) を実行します。

```js
var task = new Task("Task#pass", 1, function(error, buffer) { // error = null, buffer = []
});

task.pass(); // 待機成功で終了
```

## Task.prototype.miss

Task#miss():void は、待機失敗数を +1 します。待機失敗数 が [missable](#taskprototypemissable) 以上になると、待機失敗で終了し callback(task.error, task.buffer) を実行します。

```js
var task = new Task("Task#miss", 1, function(error, buffer) { // error = new Error("miss"), buffer = []
});

task.miss(); // 待機失敗で終了
```

## Task.prototype.exit

Task#exit():void は、待機失敗で強制終了し callback(task.error, task.buffer) を実行します。

このメソッドは [missable](#taskprototypemissable) の値を無視します。

```js
var task = new Task("too many tasks", 100, function(error, buffer) {
        console.log(error.message); // "exit"
    });

task.missable = 100;
task.exit(); // 強制終了 -> callback(new Error("exit"), task.buffer)
```


## Task.prototype.name

Task#name:String は [taskName](#new-task) を返します。

```js
var task = new Task("Task#name");

console.log(task.name); // "Task#name";
```

## Task.prototype.error

Task#error:Error は 失敗理由の設定と取得ができます。デフォルト値は null です。

```js
var task = new Task("Task#error", 1, function(error) {
        console.log(error.message); // "?"
    });

task.error = new Error("?");

console.log( taks.error.message ); // "?"

task.miss(); // 待機失敗で終了
```

## Task.prototype.state

Task#state:String は、現在の待ち合わせ状態を返します。デフォルトは "" です。  
返される文字列は "", "pass", "miss", "exit" の 4種類です。

| Task#state   | Task#finished | 状態                |
|--------------|---------------|---------------------|
| ""           | false         | 待機中(in progress)  |
| "pass"       | true          | 待機成功で終了 |
| "miss"       | true          | 待機失敗で終了 |
| "exit"       | true          | 待機失敗で終了 |

```js
var task1 = new Task();
var task2 = new Task();
var task3 = new Task();
var task4 = new Task();

task2.pass();
task3.miss();
task4.exit();

console.log( task1.state ); // ""
console.log( task2.state ); // "pass"
console.log( task3.state ); // "miss"
console.log( task4.state ); // "exit"
```

## Task.prototype.finished

Task#finished:Boolean は待機終了状態で true を返します。[task.state](#taskprototypestate) も参照してください。

```js
var task = new Task();

task.pass();

console.log( task.finished ); // true;
```

## Task.prototype.buffer

Task#buffer:Any は、バッファの設定と取得を行います。デフォルト値は空の配列(`[]`)です。

待機終了後にアクセスすると、空の配列を返します。

```js
var task = new Task("", 1, function(error, buffer) {
    console.log(buffer.join()); // "1,2,3"
});

task.buffer.push(1, 2, 3);
task.pass();
```

[Junction](./Junction) を使い連結している場合は、連結している Task と buffer を共有した状態になります。

[SharedBuffer](./SharedBuffer)を参照してください。

## Task.prototype.extend

Task#extend:UINT16 は、現在の [taskCount](#new-task) の値に、引数で指定された taskCount の値を追加します。

```js
var task = new Task("Task#extend", 1);

task.extend = 2; // taskCount は 3 になります。3 = 1 + 2

task.pass();
task.pass();
task.pass();
```

task.extend は、次々にタスクが追加されるケースで有用です。

![](http://uupaa.github.io/Task.js/slide/assets/img/task.extend.png)


## Task.prototype.missable

Task#missable:UINT16 は、現在の missable の値(待機失敗可能数)に、与えられたを追加します。デフォルト値は0です。

missable が 0 の状態では [task.miss](#taskprototypemiss) が1度呼ばれると、待機失敗で終了します。

```js
var task = new Task("Task#missable", 1, function(error, buffer) {
        if (error) {
            console.log("待機失敗");
        } else {
            console.log("待機成功");
        }
    });

task.missable = 1; // missable は 1 になります。 1 = 0 + 1

task.miss(); // missable が 1 なので、1度目の失敗は許容されます
task.pass(); // 待機成功で終了します
```

Task#missable を使うと **ある程度は失敗するかもしれない** 処理を簡単に記述できます。

例:

- CDN1 がだめなら CDN2 から画像をダウンロードする
- 2回までは失敗を許容する、3回目で諦める


## Task.prototype.passfn

Task#passfn:Function は this を bind した pass を返します。

```js
var task = new Task("Task#passfn");

foo( task.passfn, task.missfn );

function foo(passfn, missfn) {
    passfn(); // 待機成功で終了します
}
```

## Task.prototype.missfn

Task#missfn:Function は this を bind した miss を返します。

## Task.prototype.donefn

Task#donefn:Function は this を bind した done を返します。

```js
var task = new Task("Task#donefn");

var fn = task.donefn; // var fn = task.done.bind(task); と等価です
 
setTimeout(fn, 1000); // 1000ms 後に task.done() が実行され、待機成功で終了します
```


## Task.dump

Task.dump():TaskSnapShotWeakSet は、現在待機状態にある Task のインスタンスの一覧(スナップショット)を返します。
この関数を使うと、どのタスクが待ち状態のままになっているか調べる事ができます。
 
戻り値は WeakSet です。不要になると自動的に GC されます。

この関数はデバッグ用です。

```js
var task1 = new Task("in progress task 1");
var task2 = new Task("in progress task 2");


// この時点で Task.dump() を行うと 2つの task が登録されている事がわかります
console.log( Task.dump() ); // { task1, task2 }


task1.pass();

// しばらく(恐らく10秒ほど)まってから、もういちど Task.dump() を行うと、
// task1 は GC され、消えているでしょう
setTimeout(function() {
    console.log( Task.dump() ); // { task2 }
}, 10 * 1000);
```

![](http://gyazo.com/55d1f6352c7f35bf6b68f2c0ab5ea743.png)