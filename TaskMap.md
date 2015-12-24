TaskMap は複数のユーザタスクの並列動作や合流を文字列(DSL)で記述できるようになります。
ソースコードを読むだけでは把握しづらい非同期処理の流れをシンプルに明記できます。

## Namespace

TaskMap is located in global.WebModule.TaskMap.
To invoke more easily, [it can also be placed in global.TaskMap](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> TaskMap は global.WebModule.TaskMap にあります。
> より手軽に呼び出せるように、[global.TaskMap に配置することもできます](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)。

## API

- [TaskMap](#taskmap)(**taskName**:TaskNameString, **flow**:TaskFlowDSLString, **map**:FunctionObject, **callback**:Function = null):[Task](./Task#task)

## TaskMap

TaskMap(**taskName**:TaskNameString, **flow**:TaskFlowDSLString, **map**:FunctionObject, **callback**:Function = null):[Task](./Task#task) は、
**flow** をパースし、**map** に書かれたユーザタスクを順番に実行します。戻り値は [Task](./Task#task) です。

- **taskName** には一連のユーザタスクを識別するための名前を指定します。デバッグで役立ちます
- **flow** には 直列記号 `>` と 並列記号 `+` 記号を使いユーザタスクの実行順序を指定します
- **map** には `{ ユーザタスク名: 関数, ... }` を指定します
- 最後までユーザタスクを処理すると **callback** を callback(**error**:Error, **buffer**:Any):void の形で呼び出します
    - **error** には待機成功で null が、失敗で Errorオブジェクトが格納されています
    - **buffer** には task.buffer が渡されます

**flow** で指定した各ユーザタスクは function(**task**:Task, **cursor**:UINT16):void の形で呼び出します。

```js
// a, b, c の順番に関数(ユーザタスク)を呼び出し
// 一連のユーザタスク完了でコンソールに done を出力します

TaskMap("MyTaskMap", "a > b > d", {
    a: function(task) { task.pass(); },
    b: function(task) { task.pass(); },
    c: function(task) { task.pass(); },
    d: function(task) { task.pass(); },
}, function(error, buffer) {
    console.log("done");
});
```

### flow の書式

- `a > b` は、ユーザタスクa を実行後にユーザタスクb を実行します
    - `a > b` は `a -> b` と記述することもできます
- `a + b` は、ユーザタスクa とユーザタスクb を並列に実行します
- `a > 1000 > b` はユーザタスクa を実行後に 1000ms 待ち、その後にユーザタスクb を実行します
    - ms単位の数値をユーザタスク名の代わりに挿入すると、一定時間待機するユーザタスクをその場で作成できます
- **flow** に指定する識別子と記号は、それぞれが空白で区切られている必要があります
    - `"a>b>c"` はエラーになります。`"a > b > c"` と間にスペースを入れてください


### 引数 cursor の値
**cursor** は **flow** の進行状況を示す 0 から始まる値です。`>` で +1 されていきます。

```js
TaskMap("Cursor", "a > b + c + 1000 > 10 > d", {
  a: function(task, cursor) { console.log(cursor); task.pass(); }, // cursor = 0
  b: function(task, cursor) { console.log(cursor); task.pass(); }, // cursor = 1
  c: function(task, cursor) { console.log(cursor); task.pass(); }, // cursor = 1
  d: function(task, cursor) { console.log(cursor); task.pass(); }, // cursor = 3
});
```


### ユーザタスク関数内における this の値

ユーザタスク関数内における `this` は **map** を示しています。

以下は、`this.data` で `map.data` を参照している例です。

```js

var map = {
    data: { a: 111, b: 222, c: 333, d: 444 },
    a: function(task, arg) { console.log(this.data.a); task.pass(); }, // -> 111
    b: function(task, arg) { console.log(this.data.b); task.pass(); }, // -> 222
    c: function(task, arg) { console.log(this.data.c); task.pass(); }, // -> 333
    d: function(task, arg) { console.log(this.data.d); task.pass(); }, // -> 444
};

TaskMap("Task with arg", "a > b + c > d", map, function(error, buffer) { });
```


### 仕様変更に強い構造にする

ユーザタスクを Object の key の順番に実行するには、`Object.keys(map).join(" > ")` を使い **map** から **flow** を生成してください。
このように記述しておくことで、ユーザタスク数の増減に対して修正が不要な(自動的に追従する)コードになります。

```js

function a(task) { task.pass(); }
function b(task) { task.pass(); }
function c(task) { task.pass(); }
function z(task) { task.pass(); }

var map = { a: a, b: b, c: c, z: z };

// TaskMap("直列タスク", "a > b > c > z", map, callback);
TaskMap("直列タスク", Object.keys(map).join(" > "), map, callback);
```

### 直列化したユーザタスクの失敗

直列化したユーザタスクの途中で失敗すると後続のユーザタスクは実行されません。  
a が失敗した場合は、後続の b は実行しません

```js
TaskMap("a > b", {
    a: function(task) { task.miss(); },
    b: function(task) { task.pass(); }, // b は実行されません
});
```

### 並列化したユーザタスクの失敗

並列化したユーザタスクの一部が失敗しても、同じグループに属する並列実行ユーザタスクはその場で処理を中断せず、ユーザタスクを実行します。  
c が途中で失敗した場合でも d と e は中断しません。また f は先行するタスクグループが失敗するため実行されません。

```js
TaskMap("c + d + e > f", {
    c: function(task) {
        setTimeout(function() { task.miss() }, 1000); // 1000ms 後に失敗します
    },
    d: function(task) { task.pass(); }, // c が中断しても d は中断しません
    e: function(task) { task.pass(); }, // c が中断しても e は中断しません
    f: function(task) { task.pass(); }, // f は c が失敗するため実行されません
});
```

### Validation

存在しないユーザタスク名や、引数を受け取らないユーザタスクを検出すると例外が発生します。
エラーが発生した場合はソースコードを確認してください。

```js
TaskMap("invalid TaskMap", "unknown_task > bad_arguments_task", {
    bad_arguments_task: function(/* task */) {
    }
});

> TypeError: Invalid user task
```

