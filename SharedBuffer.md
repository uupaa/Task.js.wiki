このエントリでは、[Junction](./Junction) 使用時に、buffer が共有される件について説明します。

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