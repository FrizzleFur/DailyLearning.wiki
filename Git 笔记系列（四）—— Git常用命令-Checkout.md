---
title: Git 笔记系列（四）—— Git常用命令-Checkout
date: 2018-02-28 21:24:01
tags: 
    - Git
---

时间 | 更新备注
--- | ---
2018-02-28 |  新建文章
2018-06-06 |  添加checkout命令

## 引言

> 上篇介绍`Git`的流程涉及了很多命令，这篇将对介绍`Git`工作流的命令进行梳理，希望增加对`Git`的理解，方便大家的使用。

<!-- more -->

## 目录

* [Git 笔记系列（一）—— Git简介](http://frizzlefur.com/Git%20%E7%AC%94%E8%AE%B0%E7%B3%BB%E5%88%97%EF%BC%88%E4%B8%80%EF%BC%89%E2%80%94%E2%80%94%20Git%E7%AE%80%E4%BB%8B.html)
* [Git 笔记系列（二）—— Git工作流程](http://frizzlefur.com/Git%20%E7%AC%94%E8%AE%B0%E7%B3%BB%E5%88%97%EF%BC%88%E4%BA%8C%EF%BC%89%E2%80%94%E2%80%94%20Git%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%A8%8B.html)
* [Git 笔记系列（三）—— Git常用命令-一览](http://frizzlefur.com/Git%20%E7%AC%94%E8%AE%B0%E7%B3%BB%E5%88%97%EF%BC%88%E4%B8%89%EF%BC%89%E2%80%94%E2%80%94%20Git%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4-%E4%B8%80%E8%A7%88.html)
* [**Git 笔记系列（四）—— Git常用命令-Checkout**](http://frizzlefur.com/Git%20%E7%AC%94%E8%AE%B0%E7%B3%BB%E5%88%97%EF%BC%88%E5%9B%9B%EF%BC%89%E2%80%94%E2%80%94%20Git%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4-Checkout.html)
* [Git 笔记系列（五）—— Git常用命令-Branch](http://frizzlefur.com/Git%20%E7%AC%94%E8%AE%B0%E7%B3%BB%E5%88%97%EF%BC%88%E4%BA%94%EF%BC%89%E2%80%94%E2%80%94%20Git%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4-Branch.html)
* [Git 笔记系列（六）—— Git常用命令-Reset](http://frizzlefur.com/Git%20%E7%AC%94%E8%AE%B0%E7%B3%BB%E5%88%97%EF%BC%88%E5%85%AD%EF%BC%89%E2%80%94%E2%80%94%20Git%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4-Reset.html)
* [Git 笔记系列（七）—— Git常用命令-Rebase](http://frizzlefur.com/Git%20%E7%AC%94%E8%AE%B0%E7%B3%BB%E5%88%97%EF%BC%88%E4%B8%83%EF%BC%89%E2%80%94%E2%80%94%20Git%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4-Rebase.html)
* [Git 笔记系列（八）—— Git常用命令-Stash等](http://frizzlefur.com/Git%20%E7%AC%94%E8%AE%B0%E7%B3%BB%E5%88%97%EF%BC%88%E5%85%AB%EF%BC%89%E2%80%94%E2%80%94%20Git%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4-Stash.html)
* [Git 笔记系列（九）—— Git进阶](http://frizzlefur.com/Git%20%E7%AC%94%E8%AE%B0%E7%B3%BB%E5%88%97%EF%BC%88%E4%B9%9D%EF%BC%89%E2%80%94%E2%80%94%20Git%E8%BF%9B%E9%98%B6.html)


## checkout检出

**checkout作用是修改HEAD的指向，变更Index区域里的内容，修改Working Directory里的内容。**

```
git-checkout - Switch branches or restore working tree files
```
git checkout命令用于切换分支或恢复工作树文件。git checkout是git最常用的命令之一，同时也是一个很危险的命令，因为这条命令会重写工作区。

### `HEAD`是`checkout`的灵魂

检出命令（`git checkout`）是`Git`最常用的命令之一，同样也很危险，因为这条命令会重写本地工作区。

```
用法一： git checkout [-q] [<commit>] [--] <paths>...       从index中恢复文件
用法二： git checkout [<branch>]   切换分支
用法三： git checkout [-m] [[-b|--orphan] <new_branch>] [<start_point>]      从另一个提交中取出文件
```
![](http://pic-mike.oss-cn-hongkong.aliyuncs.com/qiniu/14936268612321.jpg)


下面通过一些示例，具体的看一下检出命令的不同用法。
* 命令：`git checkout branch`
检出`branch`分支。要完成如图的三个步骤，更新`HEAD`以指向`branch`分支，以`branch`指向的树更新暂存区和工作区。
* 命令：`git checkout`
汇总显示工作区、暂存区与HEAD的差异。

* 命令：`git checkout HEAD`
 同上.

* 命令：`git checkout – filename`
用暂存区中`filename`文件来覆盖工作区中的`filename`文件。相当于取消自上次执行`git add filename`以来（如果执行过）本地的修改。
这个命令很危险，因为对于本地的修改会悄无声息的覆盖，毫不留情。

* 命令：`git checkout branch – filename`
维持`HEAD`的指向不变。将`branch`所指向的提交中的`filename`替换暂存区和工作区中相应的文件。注意会将暂存区和工作区中的`filename`文件直接覆盖。

* 命令：`git checkout – ` 或写做 `git checkout .`
注意：`git checkout`命令后的参数为一个点（“.”）。这条命令最危险！会取消所有本地的修改（相对于暂存区）。相当于将暂存区的所有文件直接覆盖本地文件，不给用户任何确认的机会！

### 修改HEAD和分支指针指向

```console
//直接移动HEAD指针
$ git checkout HEAD~num
//使用分支作为参考坐标移动HEAD指针
$ git checkout BranchName~num

//直接使用HashCode移动分支指针
$ `git branch -f BranchName HashCode`

//使用其他分支作为参考坐标移动分支指针
$ `git branch -f BranchName OtherBranchName~num`
```

![](http://pic-mike.oss-cn-hongkong.aliyuncs.com/qiniu/15286770471212.jpg)

注意，`HEAD`指针是由Checkout命令修改指向，后面讲到的分支的指向由`git branch -f BranchName HashCode`来修改，可以使用`HEAD`指针作为相对位置进行修改分支的指向。

#### 修改HEAD总结

注意^与~之间的区别，当存在多个分支时，^可以用来选择分支，HEAD~i永远只选择第i级父节点的第一个分支，HEAD~i^2选择第i级父节点的第二个分支，以此类推；HEAD^=HEAD^1=HEAD~1；如果没有分支，只有一条主线，则HEAD^^^=HEAD^1^1^1=HEAD~3，如果该级几点有第二个分支，则表示为：HEAD^^^2 = HEAD~2^2. 

* “^”代表父提交,当一个提交有多个父提交时，可以通过在”^”后面跟上一个数字，表示第几个父提交，”^”相当于”^1”.
* ~<n>相当于连续的<n>个”^”.
* checkout只会移动`HEAD`指针，reset会改变`HEAD`的引用值。

### 切换分支

`git checkout branch`

当你checkout分支的时候，git做了这么三件事情

1. 将HEAD指向那个分支的最后一次commit

2. 将HEAD指向的commit里所有文件的snapshot替换掉Index区域里原来的内容

3. 将Index区域里的内容填充到Working Directory里

## Checkout总结

```
$ git checkout branch
#检出branch分支。要完成图中的三个步骤，更新HEAD以指向branch分支，以及用branch  指向的树更新暂存区和工作区。

$ git checkout
#汇总显示工作区、暂存区与HEAD的差异。

$ git checkout HEAD
#同上

$ git checkout -- filename
#用暂存区中filename文件来覆盖工作区中的filename文件。相当于取消自上次执行git add filename以来（如果执行过）的本地修改。

$ git checkout branch -- filename
#维持HEAD的指向不变。用branch所指向的提交中filename替换暂存区和工作区中相   应的文件。注意会将暂存区和工作区中的filename文件直接覆盖。

$ git checkout -- . 或写作 git checkout .
#注意git checkout 命令后的参数为一个点（“.”）。这条命令最危险！会取消所有本地的  #修改（相对于暂存区）。相当于用暂存区的所有文件直接覆盖本地文件，不给用户任何确认的机会！

$ git checkout commit_id -- file_name
#如果不加commit_id，那么git checkout -- file_name 表示恢复文件到本地版本库中最新的状态。
```

## git add 跟踪文件变化

一个文件仅仅changed是不能被commit的，Git要求只能提交Index里的东西。

所以需要git add。这个命令的意思是，把Changed的文件的内容同步到Index区域里。这样Working Directory和Index区域的内容就一致了。这个过程被称之为stage


![](http://pic-mike.oss-cn-hongkong.aliyuncs.com/qiniu/15288012547033.jpg)

这个时候git status的结果是：

```console
# Changes to be committed:
```

-  `git add filename_1 filename_2` 用一个命令向暂存区(staging)添加多个文件的方法
- `git add -A`  提交所有变化,包括删除添加和改动。
- `git add -u`  提交被修改(modified)和被删除(deleted)文件，不包括新文件(new)
- `git add .`  提交新文件(new)和被修改(modified)文件，不包括被删除(deleted)文件

### 交互式暂存

Git提供了很多脚本来辅助某些命令行任务。这里，你将看到一些交互式命令，它们帮助你方便地构建只包含特定组合和部分文件的提交。在你修改了一大批文件然后决定将这些变更分布在几个各有侧重的提交而不是单个又大又乱的提交时，这些工具非常有用。用这种方法，你可以确保你的提交在逻辑上划分为相应的变更集，以便于供和你一起工作的开发者审阅。如果你运行`git add`时加上`-i`或者`--interactive`选项，Git就进入了一个交互式的shell模式，显示一些类似于下面的信息：

```
$ git add -i
           staged     unstaged path
  1:    unchanged        +0/-1 TODO
  2:    unchanged        +1/-1 index.html
  3:    unchanged        +5/-1 lib/simplegit.rb

*** Commands ***
  1: status     2: update      3: revert     4: add untracked
  5: patch      6: diff        7: quit       8: help
What now>

```

## git commit

* Git 仓库中的提交记录保存的是你的目录下所有文件的快照，就像是把整个目录复制，然后再粘贴一样，但比复制粘贴优雅许多！

* Git 希望提交记录尽可能地轻量，因此在你每次进行提交时，它并不会盲目地复制整个目录。条件允许的情况下，它会将当前版本与仓库中的上一个版本进行对比，并把所有的差异打包到一起作为一个提交记录。

* Git 还保存了提交的历史记录。这也是为什么大多数提交记录的上面都有父节点的原因 —— 我们会在图示中用箭头来表示这种关系。对于项目组的成员来说，维护提交历史对大家都有好处。

* 关于提交记录太深入的东西咱们就不再继续探讨了，现在你可以把提交记录看作是项目的快照。提交记录非常轻量，可以快速地在这些提交记录之间切换！

使用一次新的commit，替代上一次提交
如果代码没有任何新变化，则用来改写上一次commit的提交信息

```console
$ git commit --amend -m [message]
```


* `git commit files` 进行一次包含最后一次提交加上工作目录中文件快照的提交。并且文件被添加到暂存区域。
* `git commit -a` 相当于运行 `git add` 把所有当前目录下的文件加入暂存区域再运行`git commit`.


### 撤销提交（commit）

原理就是放弃工作区和index的改动，同时HEAD指针指向前一个commit对象

```
#撤销上一次的提交
git reset --hard HEAD~1
```

 要通过git log查看提交日志，也可直接指定提交编号或序号

示例：

![](http://pic-mike.oss-cn-hongkong.aliyuncs.com/qiniu/15287143938274.jpg)

撤销提交

```console
git revert <commit-id>

```

这条命令会把指定的提交的所有修改回滚，并同时生成一个新的提交。

### 
要提交新版本a.txt，即内容为'a'的a.txt，则需要使用git add a.txt，将新版本的a.txt放到staged暂存区，然后才能使用git commit -m进行提交


而如果使用git commit -am，则可以省略git add a.txt这一步，因为git commit -am可以提交跟踪过的文件，而a.txt一开始已经被跟踪过了


## 总结

* `git checkout -- files` 把文件从暂存区域复制到工作目录，用来丢弃本地修改。
* `git checkout HEAD -- files` 回滚到复制最后一次提交。
* `git checkout HEAD filename`: Discards changes in the working directory.

![](http://pic-mike.oss-cn-hongkong.aliyuncs.com/qiniu/14936234442203.jpg)

* `git reset HEAD filename`: Unstages file changes in the staging area.

* `git reset SHA`: Can be used to reset to a previous commit in your commit history.

* `git reset -- files` 用来撤销最后一次git add files，你也可以用git reset` 撤销所有暂存区域文件。

![](http://pic-mike.oss-cn-hongkong.aliyuncs.com/qiniu/14936233428927.jpg)

## 参考

1. [图解Git](https://marklodato.github.io/visual-git-guide/index-zh-cn.html#commands-in-detail)
2. [Git Cheat Sheet | Atlassian Git Tutorial](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)
3. [Git 图解、常用命令和廖雪峰教程笔记总结 - 好好地 - SegmentFault 思否](https://segmentfault.com/a/1190000008617626)
4. [Git技术栈 - 简书](https://www.jianshu.com/p/fcfbb551e00a)
5. [Git学习02 －－暂存区，撤销修改，删除文件 - zqlmmd - 博客园](https://www.cnblogs.com/zqlmmd/p/5541334.html)
6. [git 删除文件](http://www.jianshu.com/p/c3ff8f0da85e)
7. [git的reset和checkout的区别 - 颇忒脱 - SegmentFault 思否](https://segmentfault.com/a/1190000006185954)
8. [Git - 交互式暂存](https://git-scm.com/book/zh/v1/Git-%E5%B7%A5%E5%85%B7-%E4%BA%A4%E4%BA%92%E5%BC%8F%E6%9A%82%E5%AD%98)
9. [git add --patch and --interactive](https://nuclearsquid.com/writings/git-add/)


