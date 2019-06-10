Git 简介  
  
--- You should've learned Git yesterday.  
  
内容目标  
再一次，这一篇内容的目标，依然不是 “教程”，而是 “教程” 的 “图例” —— 如果我们把真正的教程比喻成 “地图” 的话。最全面的 Git 教程在网 
 上，Pro Git，是免费的 —— 把它反复阅读若干遍，理解完整：  
  
https://git-scm.com/book/en/v2  
  
并且还有各种语言的翻译版本 —— 也包括中文。  
  
为什么你必须学会使用 Git？  
Git 是一个分布式版本控制软件 —— 听起来也许跟你没关系，但无论是谁，都会因为能够使用 Git 而节约时间、提高效率。进而，如果你居然没有一个活跃的 Github 账户，那么你正在错过人类史上前所未有的共同协作时代 —— 半点都没有夸张。同样提供 Git 工具云服务的还有 Gitlab, Bitbucket 等等。
  
并且，Github 很可能是地球上第一个给人们提供 “用作品社交” 方式的平台，你若是不能参与其中，实在是太可惜了！  
  
从逻辑上理顺 Git 基本命令  
Git 的作用，基本上可以被划分为三部分：  
  
备份文件  
跟踪文件变化  
与他人协作共同操作文件  
在一个 git 仓库中，总计有四个 “抽象层”，它们分别是：  
  
upstream repository 保存在云端的仓库  
local repository 本地仓库  
staging area 缓存区  
working directory 工作区  
其中，local repository 和 staging area 这两个抽象层的数据，保存在 working directory 根目录下的一个隐藏目录 .git/ 下；需要使用 ls -a 才能看到。  
  
  
Git 本地配置  
在命令行工具中执行以下命令：  
  
git config --global user.name "<your_name>"  
git config --global user.email <your_email_address>  
  
  
需要了解的 Bash 基本命令  
虽然 Git 也有图形化版本，但无论如何你都会接触到命令行工具。并且，谁都一样，早晚会遇到非使用命令行不可的情况。  
  
以下是常用 Bash 命令的简要说明：  
  
命令	简要说明  
cd	Change Directory 的缩写；转到指定目录  
ls	List 的缩写；列出当前目录中的内容  
mkdir	Make Directory 的缩写；在当前目录中创建一个新的目录  
pwd	Present Working Directory 的缩写；显示当前工作目录  
touch	创建一个指定名称的空新文件  
rm	Remove 的缩写；删除指定文件  
rmdir	Remove Directory 的缩写；删除指定目录  
cp	Copy 的缩写；拷贝指定文件  
mv	Move 的缩写；移动指定文件  
cat	Concatenate 的缩写；在屏幕中显示文件内容  
chmod	Change Mode 的缩写；改变文件的权限  
man	Manual 的缩写；显示指定命令的使用说明  
其中，chmod 最常用的 4 个权限分别是：  
  
  
文件权限模式	简要说明  
777	任何人都可以读、写、执行该文件  
755	任何人都可以读、执行该文件，但只有所有者可以修改  
700	只有所有者才能进行读、写、执行操作  
+x	将文件设置为可执行  
在使用 man 命令时，系统会使用 vim 文本编辑工具以只读模式打开帮助文件，常用键盘命令如下：  
  
键盘命令	简要说明  
f	向后翻屏  
b	向前翻屏  
d	向后翻半屏  
u	向前翻半屏  
j	向后翻一行  
k	向前翻一行  
h	查看 vim 帮助  
q	退出  
  

一些不错的 Git 教程
除了 Pro Git 这本书之外，还有很多值得去看：

GIT CHEATSHEET -- an interaction from nop software
Learn Git Branching
Learn Git in a Month of Lunches
Git How To
Git pretty - Solve Git Mess
Visualizing Git Concepts with D3
当然，你肯定早晚会去 Github 上找 “Awesome Git”：

https://github.com/dictcp/awesome-git

推送到远程仓库
当你想分享你的项目时，必须将其推送到上游。 这个命令很简单：git push [remote-name] [branch-name]。 当你想要将 master 分支推送到 origin 服务器时（再次说明，克隆时通常会自动帮你设置好那两个名字），那么运行这个命令就可以将你所做的备份到服务器：

$ git push origin master
只有当你有所克隆服务器的写入权限，并且之前没有人推送过时，这条命令才能生效。 当你和其他人在同一时间克隆，他们先推送到上游然后你再推送到上游，你的推送就会毫无疑问地被拒绝。 你必须先将他们的工作拉取下来并将其合并进你的工作后才能推送。 阅读 Git 分支 了解如何推送到远程仓库服务器的详细信息。

查看[remote-name] ，[branch-name]名字命令：
$ git remote -v
$ git branch -v




