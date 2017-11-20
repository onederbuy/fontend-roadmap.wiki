# git
- **初始化Git工程目录**   
  1.   创建项目目录
     `mkdir {project_dir}`
  2.   初始化Git仓库
     切换到想创建git项目的目录，`git init`初始化一个git仓库
  3. 查看当前Git项目信息
     `git ls`查看当前目录下的git项目

- 切换到想创建git项目的目录，`git init`初始化一个git仓库，git ls查看当前目录下的git项目；
- 可自行创建也可将其他人的代码克隆下来，git clone [url]将项目克隆至本目录，url可采用两种形式————https、ssh；
- 创建好项目后，可创建个人的分支，git checkout [分支名] 创建一个本地分支，git push --set-upstream origin [分支名]-创建远程仓库对应的分支，本地新建远程存在的分支时可用 git checkout -b [本地分支名] origin [远程分支名]；
- 提交更改的过程可分成四部分：本地更改、暂存、本地仓库、远程仓库，对应的操作命令有，当修改在本机中ctrl+s后就出于本机的更改中，git add [文件名]可将对应的文件存放至暂存（常用git add --all将添加所有更改），git commit -m "提交更改携带的消息"，最后一步git push可将存放在本机仓库中的更改提交到远程仓库；
- 整个过程可通过git branch -a查看所有分支；
- git fetch刷新最新的分支情况；
- git status可查看整个过程更改的提交情况；
- release上的每个点随着各个分支上的更改提交随时间变化而不同，因此一个时间段内必须将更改好的代码提交并且同步他人的代码，同步即将release上的代码拉取下来并合并自己的代码即可更新到最新。相关操作：git checkout [release名]切换至release上, git pull拉取release上最新代码，git checkout [分支名]切换回本地分支，git merge [release名]合并本分支和release上的代码；
- 如果本地的更改想保留但未提交的情况下要拉取他人的代码时，可采用git stash将本地的修改暂放一边，可通过git stash list查看存放的情况，之后拉取的操作参照上述操作；