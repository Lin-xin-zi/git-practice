# Git 速查手册（给你的专属版）

> 生成于 2026-12-06 · 环境：Windows 11 + Git 2.56.1 + Steam++ 加速器

---

## 一、先分清三个东西

| 名字 | 是什么 | 类比 | 你的状态 |
|---|---|---|---|
| **Git** | 版本管理工具，装在电脑上 | 游戏的「存档/读档」 | ✅ 已装 |
| **GitHub** | 代码托管网站 | 「云盘 + 作品展示柜」 | ✅ 通道已打通 |
| **GitHub Copilot** | AI 编程助手 | 帮你写代码的外挂队友 | 装了（和上面两个没关系） |

一句话：**Git 管本地存档，GitHub 是放存档的网站。**

---

## 二、每天必用的 6 条命令

```bash
git status                 # 我现在改了什么？（最常用，随时敲）
git diff                   # 具体改了哪几行？
git add .                  # 把改动放进"待提交"篮子
git commit -m "说明"       # 打一个存档（正式记录）
git log --oneline          # 看历史存档列表
git push                   # 把本地的存档传到 GitHub
```

**工作循环永远是这四步：**

```
改代码  →  git add .  →  git commit -m "说明"  →  git push
```

---

## 三、场景速查

| 我想…… | 命令 |
|---|---|
| 看当前状态 | `git status` |
| 看改了哪些内容 | `git diff` |
| 提交这次的修改 | `git add .` 然后 `git commit -m "说明"` |
| 查看提交历史 | `git log --oneline --graph` |
| 撤销还没提交的改动（文件恢复原样） | `git restore 文件名` |
| 撤销刚提交的一次（保留改动） | `git reset --soft HEAD~1` |
| 下载别人的项目 | `git clone 地址` |
| 拉取别人最新的改动 | `git pull` |
| 开一个新分支 | `git switch -c 分支名` |
| 看所有分支 | `git branch` |
| 切回主分支 | `git switch main` |
| 合并分支到当前分支 | `git merge 分支名` |

⚠️ **危险命令**（新手别碰，会丢数据）：`git reset --hard`、`git clean -fd`

---

## 四、提交信息怎么写

❌ 差：`git commit -m "改了点东西"`、`"update"`、`"aaa"`

✅ 好：写清楚**做了什么**，中文完全没问题

```
git commit -m "修复首页标题在手机上显示不全的问题"
git commit -m "新增关于我页面"
git commit -m "把样式提取到 styles.css"
```

---

## 五、你这台电脑的特殊注意事项

### 1. 用 GitHub 时必须开着 Steam++
Steam++ 把 `github.com` 等域名解析到 `127.0.0.1` 由它转发。**关掉 Steam++ 后 GitHub 会完全连不上**（连网页都打不开，报"拒绝连接"）。
如果哪天关掉 Steam++ 后 GitHub 抽风，重启 Steam++ 并重新开启 GitHub 加速即可。

### 2. `D:\Program Files\work` 是只读的
那个文件夹在 Program Files 下受 Windows 保护，**写不进去**。练习项目放在：

```
D:\git-practice\
```

以后自己的项目也别放 Program Files 里。

### 3. Git 已配好的全局设置

```
http.sslBackend=schannel          # 认 Steam++ 的证书
http.schannelCheckRevoke=false    # 关掉吊销检查，否则连不上
core.autocrlf=true                # Windows 换行符自动处理
init.defaultBranch=main           # 新仓库默认分支叫 main
core.quotepath=false              # 中文文件名不乱码
```

查看全部：`git config --global --list`
修改某项：`git config --global 项目名 值`

### 4. 加速器不好用时的备用下载法（镜像）

```bash
# 从镜像克隆（把 github.com 前面加 ghfast.top/）
git clone https://ghfast.top/https://github.com/用户名/仓库名.git

# 直接下 ZIP
https://ghfast.top/https://github.com/用户名/仓库名/archive/refs/heads/main.zip
```

可用镜像：`ghfast.top`、`gh-proxy.com`、`ghproxy.net`

### 5. SSH 是另一条通道

GitHub 的 SSH 走 **443 端口**在你这里直连可通（不依赖加速器）。配置写进 `C:\Users\Jjupiter\.ssh\config`：

```
Host github.com
    HostName ssh.github.com
    Port 443
    User git
```

---

## 六、新手常见困惑

**Q：改完代码忘了 commit，关掉电脑会丢吗？**
不会丢，但也没法"读档"。commit 之后才算真正存档。

**Q：commit 了但没 push，算上传了吗？**
没有。commit 存在**本地电脑**，push 才传到 GitHub。两个动作是分开的。

**Q：分支是什么？**
主分支（main）是"正式版"，分支是"试验版"。想乱改又怕弄坏，就开个分支折腾，满意了再合并。

**Q：不小心删了文件怎么办？**
如果之前 commit 过：`git restore 文件名` 就能救回来。这就是 Git 的意义。

---

## 七、下一步学什么

1. ✅ 会用 `status / add / commit / log` —— 够日常用了
2. 学会 `push / pull / clone` —— 和 GitHub 打交道
3. 学会分支（`switch -c / merge`）—— 开始做正经项目
4. 学 `.gitignore` —— 别把垃圾文件传上去
5. 学 Pull Request —— 参与别人项目 / 团队协作

---

*有不懂的直接问我，或者打开 VS Code 在终端里试，试坏了也能救回来。*
