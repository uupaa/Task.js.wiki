TaskMap を使うと、複数のタスクの並列動作や合流を文字列(DSL)で記述できるようになります。
ソースコードを読むだけでは把握しづらい複雑な非同期処理を、さらにシンプルに記述できます。

## Namespace

TaskMap オブジェクトは、WebModule 名前空間以下に配置(`WebModule.TaskMap`)されています。  

TaskMap.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
TaskMap オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。


## API

```js
TaskMap(taskName:TaskNameString, flow:TaskFlowDSLString, map:FunctionObject, callback:Function = null, arg:Any = null):Task
TaskMap.create(flow:TaskFlowDSLString, map:FunctionObject):TaskMapObject
TaskMap.run(taskName:String, taskMap:TaskMapObject, callback:Function = null, arg:Any = null):Task
```

# TaskMap
`TaskMap(taskName:TaskNameString, flow:TaskFlowDSLString, map:FunctionObject, callback:Function = null, arg:Any = null):Task` は、
flow をパースし、map に書かれたユーザタスクを順番に実行します。

flow には 直列記号 `>` と 並列記号 `+` 記号を使い、タスクの実行順序を指定します。`>` は `->` とすることもできます。 

- `a > b` は、タスクa を実行後にタスクb を実行します。`a -> b` も同様です
- `a + b` は、タスクa とタスクb を並列に実行します
- `a > 1000 > b` は、タスクa を実行後に 1000ms 待ち、その後にタスクb を実行します。一定時間待機するタスクを挿入できます
    - 数値を指定するとその時間だけスリープする空タスクを作る事ができます
- flow に指定する識別子と記号は、それぞれが空白で区切られている必要があります
    - "a>b>c" はエラーになります。"a > b > c" と指定してください

map には `{ ユーザタスク名: 関数, ... }` を指定します。実行順番が来ると、function([task:Task](./Task#new-task), [arg:Any](#arg), [cursor:UINT16](#cursor)) { ... } の形で呼び出します。

```js
TaskMap("MyTaskMap", "a > b + c + 1000 > d", {
    a: function(task) { task.pass(); },
    b: function(task) { task.pass(); },
    c: function(task) { task.pass(); },
    d: function(task) { task.pass(); },
}, function(error, buffer) {
}, ["red", "green", "blue", "black"]);

```

## cursor
cursor は flow の進行状況を示す 0 から始まる値です。`>` で +1 されていきます。

```js
TaskMap("Cursor", "a > b + c + 1000 > 10 > d", {
  a: function(task, arg, cursor) { console.log(cursor); task.pass(); }, // 0
  b: function(task, arg, cursor) { console.log(cursor); task.pass(); }, // 1
  c: function(task, arg, cursor) { console.log(cursor); task.pass(); }, // 1
  d: function(task, arg, cursor) { console.log(cursor); task.pass(); }, // 3
});
```


## arg

TaskMap に arg を指定すると、任意の値を渡す事ができます。

```js
var arg = { a: 1, b: 2, c: 3, d: 4 };

TaskMap("Task with arg", "a > b + c > d", {
    a: function(task, arg) { console.log(arg.a); task.pass(); },
    b: function(task, arg) { console.log(arg.b); task.pass(); },
    c: function(task, arg) { console.log(arg.c); task.pass(); },
    d: function(task, arg) { console.log(arg.d); task.pass(); },
}, function(error, buffer) {
}, arg);
```



## 直列タスクの flow を map から生成する

```js
// before:
function a(task) { task.pass(); }
function b(task) { task.pass(); }
function c(task) { task.pass(); }
var flow = "a > b > c";
var map = { a: a, b: b, c: c };

TaskMap("直列タスク", flow, map, callback);
```

順番に実行する場合は、`Object.keys(map).join(" > ")` を使い map から flow を生成することができます。

```js
// after:
function a(task) { task.pass(); }
function b(task) { task.pass(); }
function c(task) { task.pass(); }
var map = { a: a, b: b, c: c };

TaskMap("直列タスク", Object.keys(map).join(" > "), map, callback);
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
> TypeError: Invalid user task
```