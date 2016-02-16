このエントリでは、[Junction](./Junction) と TaskMap 使用時に、buffer が共有される件について説明します。

Junction を使い Task に階層構造をもたせた場合は、それぞれの Task は1つの同じ buffer を共有した状態 になります。これを Task における **SharedBuffer** と呼びます。

この状態では、  
task1.push("value1") は junction.push("value1") と同じ結果になり、  
task2.push("value2") も junction.push("value2") と同じ結果になります。

```js
function callback(error, buffer) { // buffer is sharedBuffer: ["junction", "value1", "value2"]
    console.log(buffer.length); // -> 3
}

var junction = new Task("Junction", 2, callback);
var task1    = new Task("Task1", 1, junction); // junction の buffer が task1 にも共有されます (SharedBuffer)
var task2    = new Task("Task2", 1, junction); // junction の buffer が task2 にも共有されます (SharedBuffer)

junction.push("junction"); // junction.buffer = ["junction"]
task1.push("value1");      // junction.buffer = ["junction", "value1"]
task2.push("value2");      // junction.buffer = ["junction", "value1", "value2"]

task1.pass();
task2.pass();
```


## SharedBuffer in TaskMap

TaskMap から呼び出されるサブタスク(以下の **getUserID**, **getPassCode**, **verify**) の **task.buffer** は **SharedBuffer** になっています。

```js
TaskMap("", "getUserID > getPassCode > verify", {
    getUserID: (task) => {
        task.buffer.user = { id: 1 };           // add task.buffer.user
        task.pass();
    },
    getPassCode: (task) => {
        task.buffer.pass = { code: 1234 };      // add task.buffer.pass
        task.pass();
    },
    verify: (task) => {
        task.buffer.unlocked = false;           // add task.buffer.locked
        if (task.buffer.user.id   === 1 &&
            task.buffer.pass.code === 1234) {
            task.buffer.unlocked = true;
        }
        task.pass();
    },
}, (error, buffer) => {
    console.log("unlocked state: ", buffer.unlocked);
});
```

`[1]` のように **task.buffer** に値や Object を代入し共有状態を解除すると、エラー(`ReferenceError("SharedBuffer has been unlinked in sub-task ...")`) が発生します。`[2]`のように修正し、共有を解除しないようにしてください。

```js
TaskMap("", "getUserID > getPassCode > verify", {
    getUserID: (task) => {
        // [1]. このコードはエラーになります
        // task.buffer = { id: 1 }; // NG. unlink SharedBuffer

        // [2]. このようにしてください
        // task.buffer.id = 1; // OK

        task.pass();
    },
    getPassCode: (task) => { },
    verify: (task) => { },
}, (error, buffer) => {
    console.log("unlocked state: ", buffer.unlocked);
});
```
