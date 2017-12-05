# git
- **初始化Git工程目录**
  1. 创建项目目录    
     `mkdir {project_dir}`
  2. 初始化Git仓库
     切换到想创建git项目的目录，`git init`初始化一个git仓库
  3. 查看当前Git项目信息
     `git ls`查看当前目录下的git项目
- **创建项目**    
  - 克隆代码:url有两张形式————https，ssh    
     `git clone {url}`
  - 创建自己的项目
- **创建本地分支**
  - `git checkout {分支名}`
- **创建远程分支**
  - 当远程不存在本地当前分支时在push前可创建远程相对应的分支
    - `git push --set-upstream origin {分支名}`
- **切换当前分支**
  - `git checkout -b {本地分支名} origin {远程分支名}`
- **项目更改完成到提交过程**
  - 本地更改
  - 暂存
  - 本地仓库
  - 远程仓库
  1. 在本地修改按下保存键即可存放至本机更改；
  2. 由本机保存存放至暂存    
     `git add {分支名}`
     添加所有更改     
     `git add --all`
  3. 将更改提交至本地git仓库    
     `git commit -m "{提交更改携带的信息}"`    
  4. 将本地git项目提交到远程仓库     
     `git push`
- **查看分支**
  - `git branch`
  - `git branch -a`查看所有分支
- **刷新分支情况**
  - `git fetch`
- **查看更改的情况**
  - `git status`
- **同步release上的代码**    
  1. 切换到release上的分支    
     `git checkout {release名}`
  2. 拉取当前release的代码    
     `git pull`
  3. 切换自己所在的分支    
     `git checkout {分支名}`
  4. 合并代码
     `git merge [当前的分支名，可省略] {分支名}`
- **本地修改暂不提交拉取他人代码时**
  - `git  stash`
  - 查看相关情况 `git stash list`
- **查看几个分支的更改的不同**
  - `git diff {本地分支名} {远程分支名}`