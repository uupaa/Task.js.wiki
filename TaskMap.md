TaskMap を使うと、複数のタスクの並列動作や合流を文字列(DSL)で記述できるようになります。
ソースコードを読むだけでは把握しづらい複雑な非同期処理を、さらにシンプルに記述できます。

# API

```js
TaskMap           = TaskMap;        // TaskMap(taskName:TaskNameString, flow:TaskFlowDSLString, map:FunctionObject|FunctionArray, callback:Function = null, taskArg:Any = null):Task
TaskMap["create"] = TaskMap_create; // TaskMap.create(plan:TaskPlanString, map:FunctionObject|FunctionArray):TaskMapObject
TaskMap["run"]    = TaskMap_run;    // TaskMap.run(taskName:String, taskMap:TaskMapObject, callback:Function, taskArg:Any = null):Task
```

# TaskMap
`TaskMap(taskName:TaskNameString, flow:TaskFlowDSLString, map:FunctionObject|FunctionArray, callback:Function = null, taskArg:Any = null):Task` は、
flow をパースし、map に書かれたユーザタスクを順番に実行します。

flow には 直列記号 `>` と 並列記号 `+` 記号を使い、タスクの実行順序を指定します。

- `a > b` は、タスクa を実行後にタスクb を実行します
- `a + b` は、タスクa とタスクb を並列に実行します
- `a > 1000 > b` は、タスクa を実行後に 1000ms 待ち、その後にタスクb を実行します。一定時間待機するタスクを挿入できます

map には `{ ユーザタスク名: 関数, ... }` を指定します。実行順番が来ると、function(task:Task, taskArg:Any, cursor:UINT16) { ... } の形で呼び出します。

- taskArg は、TaskMap に指定した taskArg の値がそのまま渡されます
- [cursor](#cursor) は 0 から始まる数値です。`>` で +1 されます

```js
TaskMap("", "a > b + c + 1000 > d", {
    a: function(task) { task.pass(); },
    b: function(task) { task.pass(); },
    c: function(task) { task.pass(); },
    d: function(task) { task.pass(); },
}, function(error, buffer) {
}, ["red", "green", "blue", "black"]);

```

## cursor
cursor は flow の進行状況を示す 0 から始まる値です。`>` で +1 されます。

```js
TaskMap("Cursor", "a > b + c + 1000 > 10 > d", {
  a: function(task, arg, cursor) { console.log(cursor); task.pass(); }, // 0
  b: function(task, arg, cursor) { console.log(cursor); task.pass(); }, // 1
  c: function(task, arg, cursor) { console.log(cursor); task.pass(); }, // 1
  d: function(task, arg, cursor) { console.log(cursor); task.pass(); }, // 3
});
```




## 配列を使った省略記法

```js
// before:
function a(task) { task.pass(); }
function b(task) { task.pass(); }
function c(task) { task.pass(); }

TaskMap("直列タスク", "a > b > c", { a: a, b: b, c: c }, callback);
```

上記のように順番に実行するタスクは、配列を使い、もっとシンプルに記述することができます。

```js
// after:
function a(task) { task.pass(); }
function b(task) { task.pass(); }
function c(task) { task.pass(); }

TaskMap("直列タスク", "", [a, b, c], callback);
```

## 引数を渡す

TaskMap に taskArg を指定すると、任意の値を渡す事ができます。

```js
var taskArg = { a: 1, b: 2, c : 3, d: 4 };

TaskMap("task with arg", "a > b + c > d", {
    a: function(task, arg) { console.log(arg.a); task.pass(); },
    b: function(task, arg) { console.log(arg.b); task.pass(); },
    c: function(task, arg) { console.log(arg.c); task.pass(); },
    d: function(task, arg) { console.log(arg.d); task.pass(); },
}, function(error, buffer) {
}, taskArg);
```

## 直列化したユーザタスクの失敗

直列化したタスクの途中で失敗すると後続のユーザタスクは実行されません。  
a が失敗した場合は、後続の b は実行しません

```js
TaskMap("a > b", {
    a: function(task) { task.miss(); },
    b: function(task) { task.pass(); }, // b は実行されません
});
```

## 並列化したユーザタスクの失敗

並列化したユーザタスクの一部が失敗しても、同じグループに属する並列実行ユーザタスクは中断しません。  
c が途中で失敗した場合でも、d と e は中断しません。

```js
TaskMap("c + d + e", {
    c: function(task) {
        setTimeout(function() { task.miss() }, 1000); // 1000ms 後に失敗
    },
    d: function(task) { task.pass(); }, // task_c が中断しても task_d は中断しません
    e: function(task) { task.pass(); }, // task_c が中断しても task_e は中断しません
});
```

## バリデーション

存在しないタスク名や、引数を受け取らないユーザタスクを検出すると例外が発生します。ソースコードを確認してください。

```js
TaskMap("invalid TaskMap", "a + b + c", {
    unknown_task_name: function(task) {},
    bad_argument: function(/* task */) {}
});
```

```js
> TypeError: Invalid user task. TaskMap_fromString(plan, map)
```