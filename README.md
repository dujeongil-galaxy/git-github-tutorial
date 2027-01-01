<div align="center">

# Git 与 GitHub 教程

**从底层讲透版本控制：三区模型、blob / tree / commit、分支原理、常用命令与上传流程**

简体中文 | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

</div>

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

---

这是一份面向新手的 **Git 教程** 与 **GitHub 入门指南**。不背命令，先讲清「文件存在哪、存档里装了什么、分支为什么一瞬间就能建好」，再落到能直接敲的命令。

读完你能独立完成：**建仓库 → 选改动 → 提交 → 开分支 → 合并 → 推送到 GitHub**。

配套一份可视化的图文笔记页面 [`index.html`](index.html)，浏览器打开即可看，含交互演示。

## 目录

- [Git 和 GitHub 到底有什么区别](#git-和-github-到底有什么区别)
- [Git 的三个区域：所有命令都是在搬东西](#git-的三个区域所有命令都是在搬东西)
- [一次提交里存了什么：blob、tree、commit](#一次提交里存了什么blobtreecommit)
- [为什么改一个字，编号就完全不同](#为什么改一个字编号就完全不同)
- [存几千次，硬盘会爆吗](#存几千次硬盘会爆吗)
- [分支只是一个标签](#分支只是一个标签)
- [新手第一个大坑：删不掉的历史](#新手第一个大坑删不掉的历史)
- [从零到第一次 push：完整流程](#从零到第一次-push完整流程)
- [常用 Git 命令速查表](#常用-git-命令速查表)
- [GitHub 上传与协作：fork、PR、star](#github-上传与协作forkprstar)
- [本地查看图文笔记页面](#本地查看图文笔记页面)
- [常见问题 FAQ](#常见问题-faq)

## Git 和 GitHub 到底有什么区别

这是搜索量最高的问题，答案其实一句话：

| | Git | GitHub |
| --- | --- | --- |
| 是什么 | 装在你电脑上的**版本控制工具** | 存放 Git 仓库的**网站** |
| 谁做的 | Linus Torvalds，2005 年，为 Linux 内核开发 | 2008 年上线，2018 年被微软以 75 亿美元收购 |
| 要联网吗 | 不需要，历史全在本地 `.git` 里 | 需要，负责云端备份与协作 |
| 解决什么 | 记录「改了什么、谁改的、为什么改」 | 解决「放在哪、谁一起改、怎么贡献」 |

同类产品：GitLab、Gitee、Bitbucket 都是「Git 仓库托管网站」，GitHub 只是其中最流行的一个。

## Git 的三个区域：所有命令都是在搬东西

![Git 三区模型：工作区、暂存区、本地仓库](assets/git-three-areas.svg)

1. **工作区**：你平时编辑的项目文件夹。随便改。
2. **暂存区**：一个「待打包的箱子」。这次想存档的改动先放进去。
3. **本地仓库**：真正的存档库，全在项目里那个叫 `.git` 的隐藏文件夹。

所以命令只有三句是核心：

```bash
git add .                     # 工作区 → 暂存区
git commit -m "改了什么"       # 暂存区 → 本地仓库
git push                      # 本地仓库 → 远程仓库（GitHub）
```

**为什么非要一个暂存区？** 因为你可能同时改了好几处，却只想把其中一部分存成一个档。先挑好放进箱子，再统一打包，这样每个存档只包含一组相关的改动，回头查历史时每次改了什么都能对上。

## 一次提交里存了什么：blob、tree、commit

![blob 组成 tree，tree 被 commit 引用](assets/git-objects.svg)

- **blob**：文件内容本身。每个文件的内容单独存成一个 blob，它不管文件名。
- **tree**：一张目录清单。记录这一层有哪些文件夹、哪些文件，每个文件对应哪个 blob。
- **commit**：一次存档。记录这次用哪张 tree，加上作者、时间、备注，以及**上一个存档是谁**。

正是「上一个存档」这根线，把成千上万个 commit 串成了一条时间线。想看任意一刻项目长什么样，顺着这条线退回那一档就行。

## 为什么改一个字，编号就完全不同

Git 靠**哈希值**（内容的指纹）来区分所有对象：一串 40 个字符的编号，由内容算出来。

- 内容一样 → 编号一样
- 只改一个字 → 编号完全不同

好处有两个：内容是天生防篡改的（改了就对不上），以及**同样的内容只会存一份**。

## 存几千次，硬盘会爆吗

不会。假设项目有 100 个文件，这次只改了 1 个：

- 没改的 99 个算出的指纹和上次一模一样 → Git 知道内容已经存过了
- 新存档直接**复用原来的 blob**，真正新写进去的只有改动的那一个文件
- 再加上定期压缩打包（GC），仓库不会按「存档次数 × 项目大小」膨胀

所以常见误区「多提交会撑爆仓库」并不成立，真正会撑爆的是**提交进历史的大文件**（见下一节）。

## 分支只是一个标签

想试新功能又怕弄坏原有代码，就开一个分支在里面折腾：成了合并回主线，败了直接扔掉。多人协作也一样——你做首页、我做支付，各开一支，做完再合并。

从底层看，分支**只是一个指向某次 commit 的标签**，所以新建分支几乎瞬间完成，也几乎不占空间。主分支本身也是分支，通常叫 `main`，每提交一次，这个标签就自动往前挪一格。

如果两个人恰好改了同一行，Git 会停下来提醒你，这就是**冲突（conflict）**，需要你自己决定保留哪一段。

```bash
git switch -c feature    # 新建分支并切过去（-c = create）
git switch main          # 回到主线
git merge feature        # 把 feature 的改动合并进来
git branch -d feature    # 合并完删掉分支
```

## 新手第一个大坑：删不掉的历史

不小心把几百兆的大文件、或者 `.env` 里的密钥提交了，赶紧删掉再提交一次——**仓库一点都没变小**。

因为之前那个存档里还记着它的 blob，它一直留在历史记录里，随时能被找回来；密钥同理，翻历史就能看到。

这类东西必须在提交**之前**排除掉：

```gitignore
node_modules/
.venv/
.env
*.pem
*.key
```

已经提交过的文件，还要从版本控制里移除（本地文件不删）：

```bash
git rm --cached .env
```

真要清理已进历史的大文件，得用 [`git filter-repo`](https://github.com/newren/git-filter-repo) 重写历史，麻烦且会影响所有协作者。一开始写对 `.gitignore` 最省事。

## 从零到第一次 push：完整流程

### 1. 安装并配置身份

Windows 装 [Git for Windows](https://git-scm.com/downloads)，macOS 敲 `git --version` 会提示安装。终端里能查到版本号就成功了。

```bash
git config --global user.name "你的名字"
git config --global user.email "you@example.com"
```

每个存档里的作者信息就来自这里，只需做一次。

### 2. 初始化仓库，查看状态

```bash
git init          # 生成 .git 文件夹，这个项目从此由 Git 管理
git status        # 哪些文件改过、哪些已进暂存区
```

### 3. 提交一个存档

```bash
git add .                          # 或 git add <文件名> 只存某一个
git commit -m "初始化个人网站"
git log --oneline --graph --all    # 看历史与分支图
```

### 4. 推到 GitHub

在 GitHub 网页新建一个仓库（**不要**勾选初始化 README），然后复制它给出的地址：

```bash
git remote add origin https://github.com/<用户名>/<仓库名>.git
git branch -M main        # GitHub 主分支默认叫 main，本地可能还叫 master
git push -u origin main   # -u 记住对应关系，以后直接 git push
```

### 5. 日常循环

```bash
git pull     # 动手前先同步队友的改动
# ……写代码……
git add .
git commit -m "修复登录页在 Safari 下的样式错位"
git push
```

## 常用 Git 命令速查表

| 目的 | 命令 |
| --- | --- |
| 看当前状态 | `git status` |
| 看具体改了哪几行 | `git diff` |
| 暂存全部 / 单个文件 | `git add .` / `git add 文件名` |
| 提交 | `git commit -m "说明"` |
| 看历史 | `git log --oneline --graph` |
| 新建并切换分支 | `git switch -c 分支名` |
| 切换分支 | `git switch 分支名` |
| 合并分支 | `git merge 分支名` |
| 丢弃某文件的改动 | `git restore 文件名` |
| 从暂存区撤出 | `git restore --staged 文件名` |
| 撤销最近一次提交（保留改动） | `git reset --soft HEAD~1` |
| 安全抵消某次提交 | `git revert 提交编号` |
| 临时收起改动 | `git stash` / `git stash pop` |
| 关联远程仓库 | `git remote add origin 地址` |
| 首次推送 | `git push -u origin main` |
| 拉取远程改动 | `git pull` |
| 克隆项目 | `git clone 地址` |

## GitHub 上传与协作：fork、PR、star

- **fork**：把别人的仓库复制一份到自己名下，随便改，不影响原项目。
- **pull request（PR）**：改好后发起 PR，请原作者审核并合并你的改动。
- **star**：点赞 + 收藏，也是开源项目的热度指标。
- **开源**：把源代码公开，让别人能查看、使用和改进。大量开源项目托管在 GitHub。

推送被拒绝（`rejected: fetch first`）通常是因为队友比你先上传了新存档、你本地还没有：先 `git pull --rebase`，处理完冲突再推。

## 本地查看图文笔记页面

仓库里的 [`index.html`](index.html) 是一个单文件的可视化笔记，含三区模型交互演示、哈希指纹演示和命令速查，**不需要联网、不依赖任何外部资源**。

直接双击打开，或者起一个本地静态服务：

```bash
python -m http.server 8000 --bind 127.0.0.1
# 浏览器访问 http://127.0.0.1:8000/
```

## 常见问题 FAQ

**Q：学 Git 需要先会编程吗？**
不需要。Git 管的是文件的版本，写文档、写论文一样能用。

**Q：`main` 和 `master` 有什么区别？**
只是默认分支的名字。GitHub 2020 年起默认用 `main`，老仓库和新版 Git 可能还是 `master`。用 `git branch --show-current` 确认自己在哪个分支。

**Q：commit message 该怎么写？**
一句话说清「做了什么」，例如 `修复登录页在 Safari 下的样式错位`，别全写 update。

**Q：可以直接用 GitHub 网页上传文件吗？**
可以，但那样没有本地提交历史，也不方便开分支。建议在本地用 Git 提交后推送。

**Q：误提交了密钥怎么办？**
立刻去对应平台**吊销密钥**，然后清理历史。历史里留着就等于公开，删文件不等于删除。

## 许可证

[MIT](LICENSE) · 内容可自由使用与转载，注明出处即可。

**关键词**：Git 教程 · GitHub 入门 · 版本控制 · 暂存区 · commit · 分支 · pull request · gitignore

## 友链

同一账号下的其他项目（有 GitHub Pages 的挂网页，没网页的挂仓库页），按建站时间从旧到新排列。

### 教程 · 工具 · 理财

- [投资理财五个公式笔记](https://github.com/dujeongil-galaxy/investment-formulas/blob/main/formulas.md)
- [Visa / Mastercard 多币种余额账本](https://dujeongil-galaxy.github.io/visa-mastercard-balance-ledger/)
- [Android 每日打卡提醒](https://github.com/dujeongil-galaxy/android-daily-checkin-reminder)
- [计算机网络入门教程](https://dujeongil-galaxy.github.io/computer-network-beginner-guide/)
- [Windows 安装原理](https://dujeongil-galaxy.github.io/windows-install-principle/)
- [hosts 文件科普](https://dujeongil-galaxy.github.io/hosts-file-explained/)

### 安全 · 维权 · 应急

- [隧道火灾怎么逃生](https://dujeongil-galaxy.github.io/tunnel-fire-escape/)
- [隧道 · 九十秒](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/)
- [12321 投诉骚扰电话指南](https://dujeongil-galaxy.github.io/12321-complaint-guide/)
- [南京 2·23 高层火灾复盘](https://dujeongil-galaxy.github.io/nanjing-223-highrise-fire/)
- [车主年检维权指南](https://dujeongil-galaxy.github.io/baoli-nianjian-weiquan/)
- [手机被盗应急指南](https://dujeongil-galaxy.github.io/phone-stolen-emergency-guide/)
- [职业学校学生权益保护指南](https://dujeongil-galaxy.github.io/vocational-student-rights/)

### 社会事件 · 公共议题

- [莆田系医院名单查询](https://dujeongil-galaxy.github.io/putian-hospital-list/)
- [螃蟹有痛觉吗？](https://dujeongil-galaxy.github.io/crab-pain/)
- [两起恶性事件记录](https://dujeongil-galaxy.github.io/jp-attacks/)
- [戒网瘾学校之后](https://dujeongil-galaxy.github.io/internet-addiction-camps/)
- [师生冲突对比](https://dujeongil-galaxy.github.io/teacher-student-conflict-cases/)
- [家庭教育 · Switch 退货话题讨论](https://dujeongil-galaxy.github.io/parenting-switch-refund-debate/)
- [家庭教育 · 女儿勇敢自信话题](https://dujeongil-galaxy.github.io/daughter-brave-over-docile/)
- [吉首校园正当防卫案](https://dujeongil-galaxy.github.io/jishou-defense-case/)
- [医生该救谁](https://dujeongil-galaxy.github.io/doctor-and-the-accused/)
- [家庭教育 · 懂事孩子吃亏话题](https://dujeongil-galaxy.github.io/docile-kid-loses-out/)
- [深圳“网约车拒绝逆行”争议： 交警核查后的后续](https://dujeongil-galaxy.github.io/shenzhen-wrong-way-case/)
- [宗教治国与女性地位](https://dujeongil-galaxy.github.io/theocracy-and-women/)
- [HPV疫苗：家长签字拒绝后学校仍施压](https://dujeongil-galaxy.github.io/hpv-vaccine-school-pressure/)
- [05后女生的隐私与消费观](https://dujeongil-galaxy.github.io/privacy-and-consumption/)

### 数据 · 观察 · 随笔

- [车载 ETC 与 NOA 收费对比](https://dujeongil-galaxy.github.io/etc-fee-comparison/)
- [双休购 ShuangxiuGo](https://dujeongil-galaxy.github.io/shuangxiugou/)
- [婚恋数据溯源核查](https://dujeongil-galaxy.github.io/dating-data-factcheck/)
- [哈韩的一个理由](https://dujeongil-galaxy.github.io/why-i-like-korea/)
- [成都地铁 16 年](https://dujeongil-galaxy.github.io/chengdu-metro-16-years/)
- [当 手写中文提醒 遇上 跨服IP争议](https://dujeongil-galaxy.github.io/cross-border-etiquette-report/)

### 站点入口

- [站点首页](https://dujeongil-galaxy.github.io/) —— 同一账号下所有项目的入口

## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
