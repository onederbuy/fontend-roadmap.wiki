# git
- **初始化Git工程目录**
  1. 创建项目目录    
     `mkdir {project_dir}`
  2. 初始化Git仓库
     切换到想创建git项目的目录，`git init`初始化一个git仓库
  3. 查看当前Git项目信息
     `git ls`查看当前目录下的git项目
- **创建项目**    
  - 克隆代码:url有两种形式————https，ssh    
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
- **本地修改不提交的情况下切换其他分支时**
  - `git stash`将修改暂放在工作现场
  - `git stash list`查看工作现场存放情况
  - 继续工作现场的修改时可用`git stash pop`将工作现场暂放的修改放到工作区，也同时删除工作现场的内容
  - 也可通过两个步骤实现，分别是`git stash apply`将工作现场的内容放到工作区，`git stash drop`删除工作现场的内容
- **查看几个分支的更改的不同**
  - `git diff {本地分支名} {远程分支名}`
- **查看分支历史记录**
  - `git log` 按项目时间轴生成各个提交记录产生的id、author、date、及commit携带的信息，如果想要得到更加精简的信息，可加上`--pretty=oneline`参数
- **版本回退**
  - 通过命令`git reset --hard HEAD^`回退到上一个版本，HEAD指代当前版本，上一个即HEAD^，上上个即HEAD^^，依次类推，可用数字指如HEAD~100
  - 通过`git log`查询得到的commit id，指代的是每个提交的版本，可通过命令`git reset --hard {commit id}`， 回到指定的版本
- **找到未来版本**
   - 如果版本回退后还想找回未来的版本，还可以通过`git reset {commit id}`重返未来版本，这时需要找回未来版本的commit id，可用命令`git reflog`查找执行的命令历史，从中找到未来版本的commit id
- **强行删除分支**
   - 如果要删除一个有修改却没合并的分支，执行`git branch -d {分支名}`会报错，提示分支还未合并，强制删除`git branch -D {分支名}`，此操作慎用