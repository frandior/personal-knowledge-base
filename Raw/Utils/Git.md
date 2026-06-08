> 初始化

```bash
git init       //用当前目录作为Git仓库
git init newDir//创建或者指定文件夹下创建.init文件夹
```

> 拷贝项目

```bash
git clone <url> [directory]
git clone <http|https>://<账号>:<密码>@<git地址> <文件夹|.>
// url 项目git地址
// <git地址>不带http|https
// directory 创建/指定本地目录  .表示不创建文件夹
```

> 配置信息

```bash
git config --global user.name '你的用户名'
git config --global user.email '你的邮箱'
```

> 文件添加到缓存

```bash
git add . //暂存新建或者变动所有文件
git add <文件名> //暂存指定文件
```

> 取消暂存文件

```bash
git reset HEAD //取消全部暂存文件
git reset HEAD <文件名> //取消指定暂存文件
```

> 保存当前改动

```bash
git stash //保存当前更改
git stash pop //恢复最近保存的更改
git stash list //列出所有保存的更改
```

> 查看相关文件的状态

```bash
git status 
```

> 查看相关文件改动前后的区别

```bash
git diff //尚未缓存的改动
git diff --cached //查看已缓存的改动
git diff HEAD //查看已缓存的与未缓存的所有改动
git diff --stat //显示摘要而非整个 diff
```

> 提交

```bash
git commit -m "注释信息"
git commit -am "注释信息"  = git add . && git commit -m "注释信息"
```

> 已跟踪文件清单中移除文件

```bash
git rm <file>
git rm -f <file>  //如果删除之前修改过并且已经放到暂存区域的话，则必须要用强制删除选项 -f
git rm --cached <file>  //仅是从跟踪清单中删除，并从暂存区域移除文件，但保留在当前工作目录 --cached
git rm –r <文件夹>  //递归删除指定文件夹，*为当前文件夹下所有
```

> 查看/创建分支

```bash
git branch  // 查看分支
git branch <分支名称> //创建分支
git branch -d <分支名称> //删除分支
git branch --set-upstream-to=<仓库名称>/<分支名称> <本地分支名称> //将本地分支和远程分支绑定 <本地分支名称>不填默认为当前分支
```

> 切换分支

```bash
git checkout <分支名称>
git checkout -b <分支名称> = git branch <分支名称> && git checkout <分支名称>
git switch <分支名称>
git switch -c <分支名称> = git branch <分支名称> && git switch <分支名称>
```

> 合并分支

```bash
git merge <分支名称>
```

> 提交历史筛选

```bash
git log --oneline //查看历史记录的简洁版本
git log --graph //查看历史中什么时候出现了分支、合并
git log --reverse //逆向显示所有日志
git log --author //查找指定用户的提交日志
git log --since={yyyy-mm-dd} //指定筛选日期 起
git log --before={yyyy-mm-dd} //指定筛选日期 前
git log --until={yyyy-mm-dd} //指定筛选日期 至
git log --after={yyyy-mm-dd} //指定筛选日期 后
git log –no-merges //选项以隐藏合并提交
```

> 远程仓库管理

```bash
git remote -v //查看远程仓库的名称和URL
git remote add <别名> <地址> //新增远程仓库
git fetch <仓库> //更新仓库数据
```

> 设置推送策略

### ==默认为simple 但同时出现两个仓库都有master的情况下，分支重命名后push和pull需要指定远程分支否则无法使用，此时可以使用upstream模式。==

```bash
git config push.default <选项>

//默认为simple 但同时出现两个仓库都有master的情况下，分支重命名后push和pull需要指定远程分支否则无法使用，此时可以使用upstream模式。

nothing 	// push操作无效，除非显式指定远程分支，例如`git push origin develop。
current 	// push当前分支到远程同名分支，如果远程同名分支不存在则自动创建同名分支。
upstream 	// push当前分支到它的upstream分支上（这一项其实用于经常从本地分支push/pull到同一远程仓库的情景，这种模式叫做central workflow）。
simple		// simple和upstream是相似的，只有一点不同，simple必须保证本地分支和它的远程upstream分支同名，否则会拒绝push操作。
matching 	// push所有本地和远程两端都存在的同名分支。
```

> 查看分支绑定关系

```bash
git branch -vv
cat .git/config //查看文件项目git配置信息
```
> worktree

| 命令 | 说明 |
| --- | --- |
| git worktree list | 查看所有工作区 |
| git worktree add <Path> <Directory> | 基于已有本地分支创建工作区 |
| git worktree prune | 实际清理无效/残留的 worktree 记录 |
| git worktree remove <Path> | 删除某个工作区目录 (-f 强制) |
| git worktree lock <Path> --reason "理由"| 锁定工作区 |
| git worktree unlock <Path> | 取消锁定 |
| git worktree move <oldPath> <newPath> | 移动工作区到新位置 |
| git worktree repair | 当仓库整体路径被移动后，修复内部链接 |


