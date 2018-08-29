# git command
## user configutration

>1.在Linux或Mac OS终端或Windows Git Bash，执行ssh-keygen命令生成SSH公钥和私钥

 `ssh-keygen -t rsa`
 
>填写SSH密钥存放目录；或直接回车存放在默认位置：

 `$HOME/.ssh/`
 
>输入SSH密钥的使用密码并记住，每次下载和上传时会用到此密码；或直接回车不设置密码

>2.查看并复制SSH公钥

 `cat ~/.ssh/id_rsa.pub`

## git init
initilize empty Git
## git remote
```
// 添加到远程库
git remote add origin git@github.com:julielee77/demo.git
// 先pull远程  由于在不同的项目合并
git pull origin master --allow-unrelated-histories
// add ,commit后即可push
git push origin master
```

## git checkout
1. git checkout -b branchName | create and switch a new branch
2. git checkout branchName 
3. git checkout fileName 

options
-f  |force
## git branch
1. git branch ［－a]  | listing braches 
2. git branch -d branchName  | delete a local branch
3. git branch -D branchName | force to delete a local branch

## git status

## git add
1. git add * | add modified files
2. git add fileName | add specified file
3. git add -a | add all files incluing untracked

## git commit
## git push 
[目前开发的push]
`git push origin <thisBranch>:refs/for/master`

删除远程分支
`git push origin --delete <branchName>`

## git reset
```
/* 撤销add */
git reset HEAD [filename]
/* 撤销commit */
git reset HEAD^ //回退到上个版本，修改还在
git reset commitId //回退到某个版本
/* 撤销push */
如上撤销commit并删除评审
/* 撤销代码合入 实际是提交了一次反向修改*/
git checkout HEAD^.
git commit -m "XXX"
git push origin HEAD:refs/for/master
```
git reset错误解决方法：
```
git reflog
git reset --hard XXXXXX
```
### git subtree
提交dist到gh-pages分支
git subtree add ...
git subtree push --prefix=dist origin gh-pages