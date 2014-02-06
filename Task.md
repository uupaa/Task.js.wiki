# Task.js

Task.js は https://github.com/uupaa/Task.js で公開されている JavaScript ライブラリです。
Browser, WebWorkers, Node.js 環境で動作し、Closure Compiler で Minify した状態でも動作します。

Task.js を組み込むと、 [`global.Task`](#Task) が追加されます。

Task は、非同期プログラミングを簡単にする仕組みを提供します。

<a name="Task">
## Task

new Task(taskCount:Integer, callback:Function/Junction, options) は、...

//TODO


<a name="Task.prototype.push">
## Task.prototype.push

Task#push(value:Any):this は、task の buffer に buffer.push(value) を行います。

<a name="Task.prototype.set">
## Task.prototype.set

Task#set(key:String, value:Any):this は、task の buffer に buffer[key] = value を行います。

<a name="Task.prototype.pass">
## Task.prototype.pass

Task#pass():this は、待機成功数を +1 します。待機成功数 が taskCount 以上になると、待機成功で終了し callback を呼びます。

<a name="Task.prototype.miss">
## Task.prototype.miss

Task#miss():this は、待機失敗数を +1 します。待機失敗数 が missable 以上になると、待機失敗で終了し callback を呼びます。

<a name="Task.prototype.exit">
## Task.prototype.exit

Task#exit():this は、待機失敗で強制終了し callback を呼びます。

<a name="Task.prototype.buffer">
## Task.prototype.buffer

Task#buffer():Array/null は、Task 内部バッファの配列を返します。  
待機が終了し Task#isFinished が true を返す状態(GC実行後)では null が帰ります。

<a name="Task.prototype.extend">
## Task.prototype.extend

Task#extend(count:Integer):this は、待機数を追加します。

<a name="Task.prototype.message">
## Task.prototype.message

Task#message(message:String):this は、待機失敗時の Error オブジェクトの文字列を指定します

<a name="Task.prototype.missable">
## Task.prototype.missable

Task#missable(count:Integer):this は、失敗可能数を追加します。

<a name="Task.prototype.isFinished">
## Task.prototype.isFinished

Task#isFinished():Boolean は、待機終了状態で true を返します。

<a name="Task.dump">
## Task.dump

Task.dump(filter:String = ""):Object は、実行中の Task の一覧のスナップショットをダンプします。  
filter を指定するとタスク名で情報を絞り込みます。

この関数はデバッグ用です。通常時は呼び出す必要はありません。

<a name="Task.drop">
## Task.drop

Task.drop():void は、スナップショットを生成するための情報を削除します。  
この関数はデバッグ用です。通常時は呼び出す必要はありません。

<a name="Task.flatten">
## Task.flatten

Task.flatten(source:Array):Array は、source に指定された2次元の配列を、新しい1次元の配列に展開し返します。

<a name="Task.arraynize">
## Task.arraynize

Task.arraynize(source:Array):Array は、source に指定された配列の値を新しい配列にコピーして返します。  
配列が数値の添字以外の値を持っていた場合は、それらの値をコピーしません。

<a name="Task.objectize">
## Task.objectize

Task.objectize(source:Array):Object は、source に指定された配列の値を新しいオブジェクトにコピーして返します。  
配列が数値の添字以外の値を持っていた場合は、それらの値をコピーします。

<a name="Task.run">
## Task.run

Task.run(taskRoute:String, taskMap:TaskMapObject/TaskMapArray, options:Object = {}):Task は、
taskRoute に指定されたユーザタスク名をパースし、taskMap に指定されたユーザタスクを実行します。

[Task.run][] を参照してください。


[Task.run]: https://github.com/uupaa/Task.js/wiki/Task.run
