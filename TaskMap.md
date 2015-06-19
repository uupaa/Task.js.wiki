
## TaskMap

TaskMap(taskName:TaskNameString, plan:TaskPlanString, map:FunctionObject|FunctionArray, callback:Function = null, taskArg:Any = null):Task は、
plan をパースし、map に指定されたユーザタスクを順番に実行します。

plan には 直列記号`>` と 並列記号`+` 記号を使い、タスクの実行順序を指定します。

- `a > b` は、タスクa を実行後にタスクb を実行します
- `a + b` は、タスクa とタスクb を並列に実行します
- 数字を指定すると、指定された値 x 1ms 待機するだけの無名タスクを生成し実行します
    - `a > 1000 > b` は、タスクa を実行後に 1000ms 待ち、その後にタスクb を実行します

map には `{ タスク名: 関数, ... }` を指定します。実行順番が来ると、function(task:Task, taskArg:Any, index:UINT16) { ... } の形で呼び出します。

- taskArg は、TaskMap に指定した taskArg の値がそのまま渡されます
- index は 0 から始まる数値です。この値はタスクを実行するたびに +1 されます


```js
TaskMap("", "a > b + c + 1000 > d", {
    a: function(task) { task.pass(); },
    b: function(task) { task.pass(); },
    c: function(task) { task.pass(); },
    d: function(task) { task.pass(); },
}, function(error, buffer) {
}, ["red", "green", "blue", "black"]);

```


## タスクを配列で指定する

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