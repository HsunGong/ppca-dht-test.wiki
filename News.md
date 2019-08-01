## News 2019-08-01:

大家注意，提交的仓库内，我只会把你们主目录下的 文件：userdef.go，其他所有文件夹拷贝到测试目录中。因此，把自己写的东西包装起来。

第二点，userdef文件中不要更改package的名字，它就是main！！！

第三点，usedef文件中如果要调用大家自己写的库，请大家用全路径方式，举个例子：我要调用`chord/`目录下的函数，那么我提交的时候改成`test/chord`，其中我的chord目录就是在主目录下的，这样评测的时候才会读到。

## News 2019-07-31 : 

### 1: What you will submit?

submit your git or http url to TA.

Require: 
(1) your repo needs to be public.
(2) your repo folder-tree is like:

- dht 
  - network(may be it is a folder, maybe some folders)
  - userdef.go # **ATTENTION**: in userdef.go, you have to change `import` to add `test`, e.g. I have 'chord', then I write `import test\chord`, while it may not work in your own computer.
  - ... others

Good sample in [`ppca-dht-tst`](https://github.com/HsunGong/ppca-dht-test).

### 2: 

大家在本地测10次如果对的有7，8次，那么就可以交给我看看了。

这个事情最后截止日期PPCA结束前一天。

大家先在本地测好了再给我。

## News 2019-07-29 : Test run

### No.1 Force Quit

Target: quit without `transfering data`, or `telling others you are quitting`. We will check whether your data is still alive and your network is still alive.

Currently, we don't have force quit tests. And no `interface` is added. Maybe Tomorrow we will give the `interface`.
And you can test your `ForceQuit` function in advance. 

**Telling me what you need in `ForceQuit`** in Issues and QQ are both accepted. **Deadline : Today**.

### No.2 Normal Test

After `go build` in test files, execute `./ppca-dht-test -l 0` will run all tests, which is also TA's offical test command.

And if you want to test advanced test only, run with `-l 1`.

## News 2019-07-24 : How to run dht tests

### Step 1

Prepare anything necessary mentioned in `Requirements`.

### Step 2

Run `go build`

### Step 3

Run `ppca-dht -l 0`, which means run all tests.

## What do we know about dht-tests?

> Anything you think is inappropriate can be submitted to the TA and we will change it immediately.

> You can give some advice of improving this test, question like:
- sleep time is too short
- we can add more tests like `bulabula`

## Older issues

### Use other packages in App?

Yes, but we will check it later. Do not use INAPPROPRIATE packages.

### Additive methods necessary?

No, recently, we have no tests for this.


