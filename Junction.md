このエントリでは Junction について説明します。

他の Task を集約する Task を Junction(合流点) と呼びます。Junction を重ねる事で Task の階層構造( Task Tree )を作る事ができます。

Junction に接続されている Task で状態変化が起きると、上位の Junction にも通知されます。さらに上位の Junction がある場合は 次々に伝播(バブルアップ)します。

```js


var junction = new Task("Junction", 2, function(error) {
    console.log("finished");
  });

var task1 = new Task("Task1", 1, junction);
var task2 = new Task("Task2", 1, junction);

task1.pass(); // → junction にも状態変化が通知されます
task2.pass(); // → junction にも状態変化が通知されます
              // → junction の待機も終了します
```


![](http://uupaa.github.io/Task.js/slide/assets/img/junction.png)


この例では、

- task1.pass() で task1 と junction の状態が変化します
- task2.pass() で task2 と junction の状態が変化します
- task2.pass() のタイミングで junction の待機も終了し、callback が呼ばれます

# 多層階層構造をコンパクトに記述 

Junction を使うとこのような Task の階層構造もコンパクトに記述できます。

```js
function callback(error) {
    console.log("finished!");
}

lv1_junction     = new Task("TopLevelJunction", 1, callback);
  lv2_junction   = new Task("2ndLevelJunction", 1, lv1_junction);
    lv3_junction = new Task("3rdLevelJunction", 2, lv2_junction);
      lv4_task1  = new Task("4thLevelJunction", 1, lv3_junction);
      lv4_task2  = new Task("4thLevelJunction", 1, lv3_junction);

lv4_task1.pass();
lv4_task2.pass(); // "finished!"
```


![](http://uupaa.github.io/Task.js/slide/assets/img/nested.junction.png)
