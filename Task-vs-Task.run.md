## Task vs Task.run 

[Task.run][] は [Task][] の機能を利用して実現しているため、  
(原理的には) [Task.run][] を使わずに、以下のコードと同様の処理を手書きする事が可能です。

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

実際にやってみると、これぐらいのボリュームになるでしょうか。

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

このように書いてしまうと、コードの意味を追うのに時間がかかりますし、仕様の改変やメンテナンスもできなくなります。  
Task.run を活用すると、このようなコードを書く必要がなくなります。

ぜひ、シンプルなコード書くように心がけて下さい。

[Task.js]: https://github.com/uupaa/Task.js/wiki/Task
[Task]: https://github.com/uupaa/Task.js/wiki/Task
[Task.run]: https://github.com/uupaa/TaskRunner.js/wiki/TaskRunner#wiki-taskrun