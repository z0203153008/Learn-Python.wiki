## [初次配置 Git](https://git-scm.com/book/zh/v2/%E8%B5%B7%E6%AD%A5-%E5%88%9D%E6%AC%A1%E8%BF%90%E8%A1%8C-Git-%E5%89%8D%E7%9A%84%E9%85%8D%E7%BD%AE)
- 设置你的用户名:
    ```
    git config --global user.name "<username>"
    ```
- 设置你的 email :
    ```
    git config --global user.email "<email>"
    ```
- 确保你的 Git 输出带有颜色:
    ```
    git config --global color.ui auto
    ```
- 对比显示原始状态:
    ```
    git config --global merge.conflictstyle diff3**  
    git config --list
    ```

## [创建 Git 库](https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E8%8E%B7%E5%8F%96-Git-%E4%BB%93%E5%BA%93) - `git init`
使用 `git init` 命令可以在当前目录下创建新的空仓库。  
运行此命令可以创建隐藏 `.git` 目录。此 `.git` 目录是仓库的核心/存储中心。它存储了所有的配置文件和目录，以及所有的 commit。
- [`.git` 下面的config文件](https://git-scm.com/book/zh/v2/%E8%87%AA%E5%AE%9A%E4%B9%89-Git-%E9%85%8D%E7%BD%AE-Git)
- [Git 内部原理 - 底层命令和高层命令](https://git-scm.com/book/zh/v2/Git-%E5%86%85%E9%83%A8%E5%8E%9F%E7%90%86-%E5%BA%95%E5%B1%82%E5%91%BD%E4%BB%A4%E5%92%8C%E9%AB%98%E5%B1%82%E5%91%BD%E4%BB%A4)
- [自定义 Git - Git Hooks](https://git-scm.com/book/zh/v2/%E8%87%AA%E5%AE%9A%E4%B9%89-Git-Git-%E9%92%A9%E5%AD%90)

## [获取 Git 仓库](https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E8%8E%B7%E5%8F%96-Git-%E4%BB%93%E5%BA%93) - `git clone`
```
git clone <path-to-repository-to-clone>
```
`git clone` 命令用于创建一个与现有仓库完全相同的副本。  
该命令:
- 会获取现有仓库的路径
- 默认地将创建一个与被克隆的仓库名称相同的目录
- 可以提供第二个参数，作为该目录的名称
- 将在现有工作目录下创建一个新的仓库

## [查看文件状态](https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E8%AE%B0%E5%BD%95%E6%AF%8F%E6%AC%A1%E6%9B%B4%E6%96%B0%E5%88%B0%E4%BB%93%E5%BA%93) - `git status`
```
git status
```
这个命令非常的重要，命令将显示仓库的当前状态：
- 告诉我们已在工作目录中被创建但 Git 尚未开始跟踪的新文件
- Git 正在跟踪的已修改文件
- 以及我们将在这门课程的后续阶段学习的很多其他信息。

## [查看提交历史](https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E6%9F%A5%E7%9C%8B%E6%8F%90%E4%BA%A4%E5%8E%86%E5%8F%B2) - `git log` `gitshow`
```
git log --oneline
```
此命令每行显示一个 commit ，只显示 SHA 的前7个字符
```
git log --stat
```
此命令会：
- 显示被修改的文件
- 显示添加/删除的行数
- 显示一个摘要，其中包含修改/删除的总文件数和总行数
```
git log -p
```
此命令会向默认输出中添加以下信息：
- 显示被修改的文件
- 先生添加/删除的行所在的位置
- 显示做出的实际更改
- 后面在加上 `-w` 会忽略仅修改了空格的行
```
git show
```
此命令显示单个 commit，用法和 `git log` 一样


## [添加更新到缓存区](https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E8%AE%B0%E5%BD%95%E6%AF%8F%E6%AC%A1%E6%9B%B4%E6%96%B0%E5%88%B0%E4%BB%93%E5%BA%93) - `git add`

```
git add <file1> <file2> … <fileN>
```
此命令：
- 可以接受多个文件名（以空格隔开）
- 此外，可以使用句点`.`来代替文件列表，告诉 Git 添加当前目录至缓存区（包括嵌套文件）

## [提交更新至仓库](https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E8%AE%B0%E5%BD%95%E6%AF%8F%E6%AC%A1%E6%9B%B4%E6%96%B0%E5%88%B0%E4%BB%93%E5%BA%93) - `git commit`
```
git commit -m "<msg>"
```
此命令：
- 添加缓存区的文件至仓库中，如果缓存区没有文件则报错.
- `msg` 为提交说明
- 这里有[Commit message 和 Change log 编写指南](http://www.ruanyifeng.com/blog/2016/01/commit_message_change_log.html)

## [查看修改内容](https://git-scm.com/docs/git-diff) - `git diff`
此命令会显示：
- 已经修改的文件
- 添加/删除的行所在的位置
- 执行的实际更改
- 
## [忽略文件](https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E8%AE%B0%E5%BD%95%E6%AF%8F%E6%AC%A1%E6%9B%B4%E6%96%B0%E5%88%B0%E4%BB%93%E5%BA%93) - `.gitignore文件`
`.gitignore` 文件用来告诉 git 不应跟踪的文件。该文件应该放在 `.git` 目录所在的目录。

## [打标签](https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E6%89%93%E6%A0%87%E7%AD%BE) - `git tag`
```
git tag -a beta -m "<msg>"
```
此命令将：
- 向最近的 commit 添加标签 beta
- 添加标签备注 msg
- 如果提供了 SHA，则向具体的 commit 添加标签

## [Git 分支](https://git-scm.com/book/zh/v2/Git-%E5%88%86%E6%94%AF-%E5%88%86%E6%94%AF%E7%AE%80%E4%BB%8B) - `git branch` `git checkout`
- `git branch` 命令用来管理 git 中的分支：
    ```
    # 列出所有分支
    git branch

    # 创建新的"footer-fix"分支
    git branch footer-fix

    # 删除"footer-fix"分支
    git branch -d footer-fix
    ```
- `git check` 命令用来切换 git 中的分支：
    ```
    # 切换到 sidebar 分支
    git checkout sidebar
    
    # 从 master 创建一个名为 footer 的分支并切换过去
    git checkout -b footer master
    ```
## [合并分支](https://git-scm.com/book/zh/v2/Git-%E5%88%86%E6%94%AF-%E5%88%86%E6%94%AF%E7%9A%84%E6%96%B0%E5%BB%BA%E4%B8%8E%E5%90%88%E5%B9%B6) - `git merge`
- `git merge` 命令用来在 git 中合并分支:
    ```
    git merge <other-branch>
    ```
- 合并有以下两种类型：
    ```
    - 快进合并 – 要合并的分支必须位于检出分支前面。检出分支的指针将向前移动，指向另一分支所指向的同一 commit。
    - 普通类型的合并
        - 两个完全不同的分支被合并
        - 创建一个合并 commit
    ```
- 遇到合并冲突时：
    ```
    - 找到并删掉存在合并冲突指示符的所有行
    - 决定保留哪些行
    - 保存文件
    - 暂存文件
    - 提交 commit
    ```
    
## [更改最后一个 commit](https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E6%92%A4%E6%B6%88%E6%93%8D%E4%BD%9C) - `git commit --amend`
```
git commit --amend
```
有时候我们提交完了才发现漏掉了几个文件没有添加，或者提交信息写错了。 此时，可以运行带有 --amend 选项的提交命令尝试重新提交。  
要再最后一次commit添加忘记的修改，只需如下操作：
- 编辑要修改的文件
- 保存文件
- add文件
- 运行 `git commit --amend`  

最终你只会有一个提交 - 第二次提交将代替第一次提交的结果。

## [还原 commit](https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E6%92%A4%E6%B6%88%E6%93%8D%E4%BD%9C) - `git revert`
```
git revert <SHA-of-commit-to-revert>
```
此命令：
- 将撤消目标 commit 所做出的更改
- 创建一个新的 commit 来记录这一更改


## [创建管理远程仓库](https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E8%BF%9C%E7%A8%8B%E4%BB%93%E5%BA%93%E7%9A%84%E4%BD%BF%E7%94%A8) - `git remote`
```
git remote add origin https://github.com/z0203153008/my-travel-plans.git
git remote -v
```
- 你可以连接到多个不同的远程仓库。
- 简写名是用于指代远程仓库位置的名称。通常该位置为 URL，但也可能是同一台计算机上的文件路径。
- `git remote add` 用于添加到新的远程仓库的连接。
- `git remote -v` 用于查看远程仓库与连接之间的详细信息。

## [推送到远程仓库]() - `git push`
```
git push origin master
```
此命令将位于 master 分支上的 commit 推送到简写名为 `origin` 的远程仓库上

## [从远程仓库拉取修改]() - `git pull` `git fetch`
```
git pull origin master
```
在运行 git pull 时，会发生以下活动：
- 远程分支上的 commit 会被复制到本地仓库
- 本地跟踪分支（`origin/master`）移到指向最新的 commit
本地跟踪分支（`origin/master`）合并到本地分支（`master`）

你可以将 git pull 命令想象成执行两步操作：
```
1. 获取远程更改（这会将 commit 添加到远程仓库，并移动跟踪分支指向它们）
2. 将本地分支与跟踪分支合并
```

```
git fetch origin master
```
`git fetch`命令只执行上面的第一步。它只检索 commit 和移动跟踪分支。它*不会*将本地分支与跟踪分支合并。