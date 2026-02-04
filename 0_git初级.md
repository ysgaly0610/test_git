###### 	 Git笔记<br>整理汇总<br>*2026年2月3日`软哨硬吃`*



[TOC]
# 资料汇总

- 项目需要多AI协同工作，对git规范提出了要求，故将所学git整理归纳。

## 官方资料

> - Git 完整命令手册地址：http://git-scm.com/docs
>- 官方文档[Git](https://git-scm.com/book/zh/v2)
> - PDF 版命令手册：[github-git-cheat-sheet.pdf](https://www.runoob.com/manual/github-git-cheat-sheet.pdf)
>- https://www.git-tower.com/learn/git/ebook/cn/command-line/advanced-topics/git-flow)
> 
>



## 资源文档

> - Github漫游指南（优秀笔记）：[Home Page](https://github.phodal.com/#/)
>
> - Git备忘录[GitHub Git 备忘单 - GitHub Cheatsheets](https://training.github.com/downloads/zh_CN/github-git-cheat-sheet/)
>
> - Monorepo：[5分钟搞懂Monorepo - 简书](https://www.jianshu.com/p/c10d0b8c5581)
>
> - git flow：https://www.jianshu.com/p/c10d0b8c5581
>
> - Learning Git Branching: https://learngitbranching.js.org/?locale=zh_CN (帮助学习 Git 分支用法)
>

>  **FastGitHub 加速原理**
>
>  `FastGitHub` 运行在本机/局域网的 GitHub 加速工具，通过ip测速、接管 DNS + 反向代理的方式，提升国内访问 GitHub 的速度，解决打不开、git clone/push 失败等问题
>
>  - 修改本机的 `DNS` 服务
>  - 解析匹配的[域名](https://cloud.tencent.com/product/domain?from_column=20065&from=20065)为 `FastGithub` 的 IP
>  - 请求安全 `DNS` 服务 (`dnscrypt-proxy`) 获取相应域名的 `IP`
>  - 选择最优的 `IP` 进行 `SSH` 或 `HTTPS` 反向代理



## 公司禁止vpn如何访问github

> 获取最新ip：https://raw.hellogithub.com/hosts
>
> 更换dns并刷新
>
> `C:\Windows\System32\drivers\etc\`

## 三个测试



> - [Git 测验 1 | 菜鸟工具](https://www.jyshare.com/quiz/7106/)
> - [Git 测验 2 | 菜鸟工具](https://www.jyshare.com/quiz/7107/)
> - [Git 测验 3 | 菜鸟工具](https://www.jyshare.com/quiz/7108/)



# Slow Start

## git配置





> **我的配置文件**
> 
> 直接编辑文件比用命令更便捷，Linux在`~/.gitconfig`，win在`C:\Users\<用户名>\.gitconfig`。
> 
> *==🦜==*
> 
> ```.gitconfig
> [user]
> 	name = RoadS1de          # 提交时显示的用户名，和github账号无关，可以随便填
> 	email = wpp147@foxmail.com  # 提交时显示的邮箱地址
> 
> # 凭证管理配置
> [credential]
> 	helper = store  # https凭证明文存储在 ~/.git-credentials 文件中，实现HTTPS仓库免密
> 
> # HTTP/HTTPS 传输配置
> [http]
> 	sslbackend = openssl        # 使用 OpenSSL 作为 SSL 后端
> 	sslVerify = false           # 禁用 SSL 证书验证（内网无所谓，外网可能存在安全风险）
> 	postBuffer = 524288000      # POST 缓冲区大小设为 500MB，用于大文件推送
> 	lowSpeedLimit = 0           # 最低速度限制设为 0（无限制）
> 	lowSpeedTime = 999999       # 低速时间限制设为极大值，防止超时
> 	version = HTTP/1.1          # 使用 HTTP/1.1 协议版本
> 
> # diff工具
> [merge]
> 	tool = bc 
> 
> # 核心配置
> [core]
> 	editor = code --wait  # 默认编辑器：VSCode，--wait 保证 Git 等待保存并关闭文件后才继续git
> [diff]
> 	tool = bc
> ```
>








>  **（1）Git 默认文本编辑器一般是Vim， VS Code 需要重新设置**
>  
>  *==🦜==*
>  
>  ```bash
>  git config --global core.editor "code --wait"
>  ```
>

> **（2）差异分析工具**
>
> *==🦜==*
>
> ```bash
> git config --global merge.tool vimdiff
> ```
>
> 个人更喜欢vscode，大部分人选择配置beyond compare：[beyond compare](https://www.scootersoftware.com/download.php?spm=5176.28103460.0.0.96a07551w4Eh5v)(需要配置环境变量path，确保终端能打开)
>





> **（3）查看配置是否生效**
>
> *==🦜==*
>
> ```bash
> git config --list #配置完查看
> ```
>
> 1. 重复的变量名来自不同的配置文件，Git 实际采用的是最后一个（比如 /etc/gitconfig 和 ~/.gitconfig）
> 2. git配置区分系统级（git的存储、缓冲区之类的设置）、用户级、项目级。

## SSH配置

> **（1）keygen**
> 
> 1. 生成一次非对称密钥，拿着私钥（身份证）到不同的电脑(公司的/个人的）都可以免密操作仓库。
> 2. 一个比喻：私钥是身份证，公钥是备案信息。想去哪里就去哪里备案——公钥放github服务器、ubuntu服务器







## 创建仓库

> > 1. 官网创建再`clone`
> >
> > 2. 在本地文件中`init`——`init`创建库带来的麻烦比较多：main和master的区别、readme、.gitignore、LICENSE等



==不推荐init创建==





> **（1）简单的操作步骤**
> 
> *==🦜==*
> 
> ```bash
> git init    
> git add .    
> git commit  
> ```
>

## 基本操作

【金山文档 | WPS云文档】 git思维导图
https://www.kdocs.cn/l/cj2MO6WONIx7




> **（1）提交到暂存区**
> 
> *==🦜==*
> 
> ```bash
> git add .
> ```
>



> **（2）查看文件状态**
>
> 查看上次提交后是否有对文件再修改？
>
> *==🦜==*
>
> ```bash
> git status
> ```



> **（3）提交备注信息**
> 
> *==🦜==*
> 
> ```bash
> git commit -m "备注消息"
> ```



> **（4）查看仓库提交历史**
> 
> *==🦜==*
> 
> ```bash
> git log
> ```



> **（5）查看 commit 命令的可用选项**
> 
> *==🦜==*
> 
> ```bash
> git commit --help
> ```



> **（6）切换分支**
> 
> *==🦜==*
> 
> ```bash
> git checkout <分支名>
> ```
> 
> - 如果分支不存在，使用 `-b` 选项来创建：
> 
> *==🦜==*
> 
> ```bash
> git checkout -b <分支名>
> ```



> **（7）合并分支**
>
> 当前分支和"b1"分支合并
>
> *==🦜==*
>
> ```bash
> git merge b1
> ```



> **（8）删除分支**
> 
> *==🦜==*
> 
> ```bash
> git branch -d <分支名>
> ```



> **（9）添加远程仓库**
>
> 远程仓库 "https://abc.xyz/d/e.git" 添加为 "origin"
>
> *==🦜==*
>
> ```bash
> git remote add origin https://abc.xyz/d/e.git
> ```



> **（10）本地仓库推送到远程**
> 
> *==🦜==*
> 
> ```bash
> git push origin
> ```



> **（11）获取远程仓库修改**
>
> - 获取远程仓库" origin" 的所有修改历史记录
> - 将提交、文件和引用从远程存储库下载到本地存储库中：
>
> *==🦜==*
>
> ```bash
> git fetch origin
> ```



> **（12）显示分支差异**
>
> 显示当前分支和其他分支的差异
>
> *==🦜==*
>
> ```bash
> git diff <其他分支>
> ```



## git pull 

==`pull`是`fetch` 与 `merge`的组合==

# 命令汇总

---



## 提交与修改



Git 的工作就是创建和保存你的项目的快照及与之后的快照进行对比。
下表列出了有关创建与提交你的项目的快照的命令。

| 命令                                | 说明                                     |
| :---------------------------------- | :--------------------------------------- |
| `git add`                           | 添加文件到暂存区                         |
| `git status`                        | 查看仓库当前的状态，显示有变更的文件。   |
| `git diff`                          | 比较文件的不同，即暂存区和工作区的差异。 |
| `git difftool`                      | 使用外部差异工具查看和比较文件的更改。   |
| `git range-diff`                    | 比较两个提交范围之间的差异。             |
| `git commit`                        | 提交暂存区到本地仓库。                   |
| `git reset`                         | 回退版本。                               |
| `git rm`                            | 将文件从暂存区和工作区中删除。           |
| `git mv`                            | 移动或重命名工作区文件。                 |
| `git notes`                         | 添加注释。                               |
| `git checkout`                      | 分支切换。                               |
| `git switch （Git 2.23 版本引入）`  | 更清晰地切换分支。                       |
| `git restore （Git 2.23 版本引入）` | 恢复或撤销文件的更改。                   |
| `git show`                          | 显示 Git 对象的详细信息。                |

## 提交日志

| 命令               | 说明                                                         |
| :----------------- | :----------------------------------------------------------- |
| `git log`          | 查看历史提交记录                                             |
| `git blame <file>` | 以列表形式查看指定文件的历史修改记录                         |
| `git shortlog`     | 生成简洁的提交日志摘要                                       |
| `git describe`     | 生成一个可读的字符串，该字符串基于 Git 的标签系统来描述当前的提交 |

## 远程操作

| 命令            | 说明                        |
| :-------------- | :-------------------------- |
| `git remote`    | 远程仓库操作                |
| `git fetch`     | 从远程获取代码库            |
| `git pull`      | 下载远程代码并合并          |
| `git push`      | 上传远程代码并合并          |
| `git submodule` | 管理包含其他 Git 仓库的项目 |

## 文件状态

配合工作区、暂存区、本地仓库、远程仓库理解。

> **（1）未跟踪（Untracked）**
> 
> 新建文件，Git 尚未跟踪
> 
> *==🦜==*
> 
> ```bash
> touch file.txt
> ```

> **（2）已跟踪（Tracked）**
> 
> `git add` 后，文件加入**版本控制**（暂存区）
> 
> *==🦜==*
> 
> ```bash
> git add file.txt
> ```

> **（3）已修改（Modified）**
> 
> ==已跟踪文件==被修改，但还未暂存
> 
> *==🦜==*
> 
> ```bash
> echo "update" > file.txt
> ```

> **（4）已暂存（Staged）**
> 
> `git add` 放入暂存区，准备提交
> 
> *==🦜==*
> 
> ```bash
> git add file.txt
> ```

> **（5）已提交（Committed）**
> 
> `git commit` 暂存内容保存到本地仓库
> 
> *==🦜==*
> 
> ```bash
> git commit -m "message"
> ```



# 日常使用

---



## **Scenario 1**

==模拟初入公司的git使用==

> **（1）克隆仓库**
> 
> 参与一个已有项目，首先克隆远程仓库到本地
> 
> *==🦜==*
> 
> ```bash
> git clone https://github.com/username/repo.git #或ssh仓库
> ```

> **（2）创建新分支**
> 
> 通常创建一个新分支，避免直接在 master 分支开发
> 
> *==🦜==*
> 
> ```bash
> git checkout -b new-feature
> ```

> **（3）暂存文件**
> 
> 修改过的文件添加到暂存区
> 
> *==🦜==*
> 
> ```bash
> git add filename
> # 添加工作区所有修改的文件
> git add .
> ```

> **（4）提交更改**
> 
> 提交到本地仓库，并备注
> 
> *==🦜==*
> 
> ```bash
> git commit -m "我是无情的备注信息"
> ```

> **（5）拉取最新更改**
> 
> 在推送本地更改之前，最好从远程仓库拉取最新的更改，以避免冲突
> 
> *==🦜==*
> 
> ```bash
> git pull origin main
> # 或者如果在新的分支上工作
> git pull origin new-feature
> ```

> **（6）推送更改**
> 
> 将本地的提交推送到远程仓库
> 
> *==🦜==*
> 
> ```bash
> git push origin new-feature
> ```

> **（7）创建 Pull Request**
> 
> 在 GitHub/其他平台上创建 `Pull Request`/`Merge Request`（GitLab 可能的叫法），邀请团队成员代码审查。PR 后更改合并到主分支

> **（8）合并更改**
> 
> 远程仓库主分支合并到本地分支
> 
> *==🦜==*
> 
> ```bash
> git checkout main
> git pull origin main
> git merge new-feature
> ```

> **（9）删除分支**
> 
> 删除本地不再需要的功能分支
> 
> *==🦜==*
> 
> ```bash
> git branch -d new-feature
> ```
> 
> 或从远程仓库删除分支：
> 
> *==🦜==*
> 
> ```bash
> git push origin --delete new-feature
> ```



## Scenario 2

==解决代码冲突==

> **（1）冲突产生原因**
> 
> 两个分支修改了同一文件的同一部分或同一文件名，在合并时 Git 无法自动决定保留哪个版本

> **（2）合并前先获取**
> 
> 在合并前先获取远程最新代码，查看差异
> 
> *==🦜==*
> 
> ```bash
> # 获取远程仓库的最新信息（不会自动合并）
> git fetch origin
> 
> # 查看本地分支和远程分支的差异
> git diff origin/main
> 
> # 查看远程分支列表
> git branch -r
> ```

> **（3）发现冲突**
> 
> 尝试合并或拉取时，Git 会提示冲突
> 
> *==🦜==*
> 
> ```bash
> git pull origin main
> # 或
> git merge feature-branch
> 
> # 输出类似：
> # Auto-merging file.txt
> # CONFLICT (content): Merge conflict in file.txt
> # Automatic merge failed; fix conflicts and then commit the result.
> ```

> **（4）查看冲突文件**
> 
> 使用 status 查看哪些文件存在冲突
> 
> *==🦜==*
> 
> ```bash
> git status
> 
> # 输出会显示：
> # Unmerged paths:
> #   both modified:   file.txt
> ```

> **（5）解决冲突步骤**
> 
> **a. 沟通优先**：与另一位开发者沟通，商定代码取舍方案
> 
> **b. 打开冲突文件**：Git 会在文件中标记冲突区域
> 
> ```
> <<<<<<< HEAD
> 你的代码
> =======
> 别人的代码
> >>>>>>> feature-branch
> ```
> 
> **c. 手动编辑**：删除冲突标记，保留需要的代码
> 
> **d. 标记为已解决**：将修改后的文件添加到暂存区
> 
> **e. 完成合并**：提交解决冲突后的代码
> 
> *==🦜==*
> 
> ```bash
> git commit -m "解决与 feature-branch 的合并冲突"
> git push origin main
> ```

> **（6）放弃合并**
> 
> 取消本次合并，恢复到合并前状态
> 
> *==🦜==*
> 
> ```bash
> git merge --abort
> # 或取消 pull 操作
> git reset --hard HEAD
> ```


> **（8）预防冲突的最佳实践**
> 
> - 频繁拉取远程代码：`git pull origin main` 保持同步
> - 小步提交：避免一次性修改大量文件
> - 及时推送：不要长时间不推送本地代码
> - 分工明确：团队成员尽量避免同时修改同一文件
> - 使用 rebase：`git pull --rebase` 保持整洁的提交历史




# .gitignore 文件写法

#是注释，会被git忽略，空行无实际意义

通配符

- `test.txt`  忽略根目录下的 `test.txt`。

- `src/test.txt` 忽略 `src` 目录下的 `test.txt`

- `*`：匹配任意个字符（0个或多个），但不包含目录分隔符 `/`。

- `?`：匹配任意单个字符。

- `**`：匹配==任意层级==的目录（常用于深度匹配）。

- `**/build` -> 忽略任何位置下的 `build` 目录或文件（如 `src/build`, `build`, `a/b/c/build`）。

  







> **(1) 例：Cmake**
> 
> cmake通常屏蔽build目录下所有内容、生成的临时文件等
> 
> *==🦜==*
>
> ```.gitignore
> # CMake 生成文件
> CMakeCache.txt
> CMakeFiles/
> cmake_install.cmake
> Makefile
> *.cmake
> !CMakeLists.txt  # 确保不忽略CMakeLists.txt本身
> 
> # 屏蔽根目录下的 build 目录
> build/
> 
> # 屏蔽任何层级下的 build 目录（推荐，更全面）
> **/build/
> 
> # 屏蔽常见的 IDE 构建目录（如 CLion 自动生成的）
> cmake-build-*/
> 
> 
> # 编译器生成的临时文件
> *.o
> *.a
> *.so
> *.dylib
> *.exe
> *.out
> 
> ```





# 公司提交规范



---

==提交原则==

1. ==单一职责==：每次提交只能包含同一类别，不混合不同类型
2. ==小而清晰==：每次提交不能超过 3 个问题，确保改动明确
3. ==信息规范==：提交信息必须使用指定前缀和简洁描述

---

## 🔄 前缀分类与作用

### 🚀 功能相关

> **`feat`** - 新增功能或页面
> 
> 示例：`feat: 增加用户登录功能`

> **`fix`** - 修复 Bug 或问题
> 
> 示例：`fix: 修复登录页面的登录失败Bug`

> **`modify`** - 修改已有功能
> 
> 示例：`modify: 修改订单页面的支付功能`

> **`delete`** - 删除功能或文件
> 
> 示例：`delete: 删除旧版支付页面`

### ⚡ 优化/重构相关

> **`perf`** - 优化代码或性能改进
> 
> 示例：`perf: 提升查询性能`

> **`refactor`** - 重构代码，不涉及功能新增或 Bug 修复
> 
> 示例：`refactor: 重构用户管理模块`

### 🎨 样式和文档相关

> **`style`** - 代码风格变动，和功能无关
> 
> 示例：`style: 规范化代码缩进和格式`

> **`docs`** - 文档修改或注释变更
> 
> 示例：`docs: 更新API使用文档`

### 🔧 构建和工具相关

> **`build`** - 构建工具或依赖相关的更改
> 
> 示例：`build: 添加webpack配置`

> **`chore`** - 非 src/test 的项目配置修改
> 
> 示例：`chore: 更新依赖库`

> **`ci`** - 持续集成配置相关的修改
> 
> 示例：`ci: 修改GitHub Actions的构建流程`

### 🧪 测试和自动化

> **`test`** - 新增或修改测试用例
> 
> 示例：`test: 添加用户模块的单元测试`

> **`workflow`** - 工作流改进
> 
> 示例：`workflow: 优化CI工作流`

### 📁 其他

> **`revert`** - 撤销某次提交
> 
> 示例：`revert: 回滚上次对登录功能的修改`

> **`types`** - 修改类型定义文件
> 
> 示例：`types: 更新TypeScript类型定义`

> **`wip`** - 开发中，未完成的提交
> 
> 示例：`wip: 初始化用户管理功能`



# git在AI中使用



# 常见面试题

 ## 理论

 ### 简述 Git 的原理和工作流程
> Git 是一个==分布式版本控制系统==，基于快照（snapshot）而非差异存储。它通过提交（commit）记录每次代码变更，每个提交都有唯一的哈希值。工作流程通常包括：初始化仓库、添加文件、提交更改、推送到远程仓库等。
>
> 它和SVN的区别：
>
> - **Git 是分布式的，SVN 不是**：这是 Git 和其它非分布式的版本控制系统，例如 SVN，CVS 等，最核心的区别。
> - **Git 把内容按元数据方式存储，而 SVN 是按文件：**所有的资源控制系统都是把文件的元信息隐藏在一个类似 .svn、.cvs 等的文件夹里。
> - **Git 分支和 SVN 的分支不同：**分支在 SVN 中一点都不特别，其实它就是版本库中的另外一个目录。
> - **Git 没有一个全局的版本号，而 SVN 有：**目前为止这是跟 SVN 相比 Git 缺少的最大的一个特征。
> - **Git 的内容完整性要优于 SVN：**Git 的内容存储使用的是 SHA-1 哈希算法。这能确保代码内容的完整性，确保在遇到磁盘故障和网络问题时降低对版本库的破坏。



 ### 什么是版本控制系统？为什么需要版本控制系统？
> 版本控制系统用于跟踪文件或目录随时间的变化。它允许开发者回溯历史、协作开发、管理不同版本的代码。使用版本控制系统可以提高团队协作效率，防止代码丢失，并便于调试和发布管理。

 ###  git fetch 和 git pull 命令的区别？  

> - `git fetch`：从远程仓库获取最新数据，但不自动合并到本地分支。仅更新远程分支信息。  
> - `git pull`：相当于 `git fetch` + `git merge`，会拉取并自动合并远程分支到当前分支。
>

### git rebase 和 git merge 命令的区别？  
>
> - `git merge`：将两个分支的历史合并为一个，保留完整的历史记录，形成“分叉”结构。  
> - `git rebase`：将当前分支的提交“重放”到目标分支上，使历史线性化，看起来像是连续提交，但会修改提交历史。

### 什么是 Git Flow，它有什么好处？
> Git Flow 是一种标准化的分支管理策略，包含主干分支（main/master）、开发分支（develop）、功能分支（feature）、发布分支（release）和热修复分支（hotfix）。其好处是清晰的流程、明确的职责划分，适合大型项目迭代。

### 什么是暂存区？Git 为什么需要暂存区？
> 暂存区（Staging Area）是 Git 中介于工作目录和提交之间的区域。用于选择哪些修改要包含在下一次提交中。它提供了灵活性，允许开发者精细控制提交内容，实现“部分提交”。

 ## 实践

### 分享下你团队中使用 Git 协作开发流程（从拉取项目到上线）
> 典型流程：克隆仓库 → 创建功能分支 → 开发并提交 → 推送分支 → 提交 PR（Pull Request） → 审查代码 → 合并到 develop 或 main → 构建部署 → 上线。

###  如何控制某些文件不被提交？
> 使用 `.gitignore` 文件，列出不需要纳入版本控制的文件或目录（如日志、临时文件、配置文件等），避免误提交。

### 什么情况下提交会冲突，如何解决冲突？
> 冲突发生在多个开发者修改了同一文件的相同行时。解决方式：手动编辑冲突文件，选择保留的内容，标记冲突区域已解决，然后提交。

### 改错了代码、删除了文件，如何恢复？ 
>
> - 改错代码：使用 `git checkout HEAD -- <file>` 恢复文件到最近提交状态。  
> - 删除文件：使用 `git restore <file>` 或 `git checkout HEAD -- <file>` 恢复。若已提交，可使用 `git reset` 或 `git revert` 回滚。

### 提交错文件，如何撤销？  
>
> - 若尚未推送：使用 `git reset HEAD~1` 撤销最近一次提交。  
> - 若已推送：使用 `git revert` 创建一个新的反向提交，或 `git reset --hard`（谨慎使用）。

### 团队开发中，如何区分和管理分支？
> 采用规范命名（如 `feature/login`, `bugfix/timeout`），结合 Git Flow 或 GitHub Flow。使用分支保护规则、PR 审查机制，确保代码质量。

### 你负责团队如何管理项目代码？
> 制定统一的开发规范、分支策略、代码审查流程；引入 CI/CD 自动化测试；定期进行代码重构与技术评审；使用权限管理控制访问。

### 如何防止错误代码提交？ 
>
> - 使用 `.gitignore` 防止误提交。  
> - 设置预提交钩子（pre-commit hook）运行检查。  
> - 强制代码审查（Code Review）。  
> - 启用 CI 流程自动检测错误。  
> - 建立规范的提交信息格式。





# The End
