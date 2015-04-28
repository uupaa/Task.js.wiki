## Task vs Task.run 

[Task.run][] は、[Task][] の機能を活用することで実現しています。Task.run を使うとコードがシンプルになり見通しが大きく改善します。
  
このエントリでは、一連のタスク(`task_a を実行し、task_a が終了したら task_b と task_c を並列に実行し、それらが終了しだい task_d を実行する`)ケースを、
Task.run でコーディングした場合(Code A)と、 Task.run を使わずにコーディングした場合(Code B)を例に、
Task.run のメンテナンスビリティの良さを示します。

## Code A

Task.run で記述した例です。

```js
    var sharedBuffer = [];

    Task.run("task_a > task_b + task_c > task_d", {
        task_a: function(task) { task.pass(); },
        task_b: function(task) { task.pass(); },
        task_c: function(task) { task.pass(); },
        task_d: function(task) { task.pass(); },
    }, function(err, buffer, task) {
        console.log("finished");
    }, { buffer: sharedBuffer });
```

## Code B

Task.run を使わず、Task で記述した例です。

```js
    var sharedBuffer = [];
    var taskMap = {
        task_a: function(task) { task.pass(); },
        task_b: function(task) { task.pass(); },
        task_c: function(task) { task.pass(); },
        task_d: function(task) { task.pass(); },
    };

    var junction = new Task(3, function(err, buffer, task) {
            console.log("finished");            
        }, { buffer: sharedBuffer });

    var taskGroup1 = new Task(1, function(err) {
            if (err) {
                junction.miss();
            } else {
                junction.pass();
                taskMap.task_b(taskGroup2);
                taskMap.task_c(taskGroup2);
            }
        }, { buffer: sharedBuffer });

    var taskGroup2 = new Task(2, function(err) {
            if (err) {
                junction.miss();
            } else {
                junction.pass();
                taskMap.task_d(taskGroup3);
            }
        }, { buffer: sharedBuffer });

    var taskGroup3 = new Task(1, function(err) {
            if (err) {
                junction.miss();
            } else {
                junction.pass();
            }
        }, { buffer: sharedBuffer });

    taskMap.task_a(taskGroup1);
```

[Task]: https://github.com/uupaa/Task.js/wiki/Task
[Task.run]: https://github.com/uupaa/TaskRunner.js/wiki/TaskRunner#taskrun