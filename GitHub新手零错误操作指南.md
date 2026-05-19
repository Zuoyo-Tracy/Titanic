# GitHub 新手零错误操作指南

---

## 第一部分：安装 Git

**1. 下载 Git**
打开浏览器，访问：`https://git-scm.com/download/win`
页面会自动开始下载，等下载完成。

**2. 安装 Git**
双击下载的 `.exe` 文件，全程点 **Next**，最后点 **Install**，完成后点 **Finish**。

**3. 验证安装成功**
按 `Win + R`，输入 `cmd`，回车，打开黑色窗口，输入：
```
git --version
```
如果显示 `git version 2.xx.x`，说明安装成功。

---

## 第二部分：第一次配置（只需做一次）

在刚才打开的黑色窗口中，依次输入以下两行（把引号里的内容替换成你自己的）：

```
git config --global user.name "Zuoyo-Tracy"
```
按回车，再输入：
```
git config --global user.email "你的邮箱@example.com"
```
按回车。没有任何提示就是成功了。

---

## 第三部分：把仓库下载到电脑上（克隆）

**1. 选择一个存放位置**
比如你想放在桌面，在黑色窗口输入：
```
cd Desktop
```

**2. 克隆仓库**
```
git clone https://github.com/Zuoyo-Tracy/Titanic.git
```
等待完成后，桌面会出现一个叫 `Titanic` 的文件夹，这就是你的仓库。

**3. 进入仓库文件夹**
```
cd Titanic
```
以后每次打开黑色窗口，都要先 `cd` 进这个文件夹才能操作。

---

## 第四部分：日常使用（每次改完文件后执行）

**场景：你在 Titanic 文件夹里新建或修改了文件，想保存到 GitHub。**

按顺序执行以下三条命令：

**第 1 步：暂存所有改动**
```
git add .
```
注意 `add` 后面有个空格和一个点，不要漏掉。

**第 2 步：提交，并写下你做了什么**
```
git commit -m "这里写你做了什么，比如：新增泰坦尼克数据清洗代码"
```
引号里的内容可以任意修改，建议写中文描述。

**第 3 步：推送到 GitHub**
```
git push
```
第一次执行这步会弹出登录窗口，用你的 GitHub 账号登录即可。

---

## 第五部分：在另一台电脑上同步最新内容

```
git pull
```
一条命令，把 GitHub 上最新的内容同步到本地。

---

## 常见报错及解决方法

| 报错信息 | 原因 | 解决方法 |
|---------|------|---------|
| `not a git repository` | 没有 cd 进仓库文件夹 | 重新执行 `cd Titanic` |
| `Please tell me who you are` | 没做第二部分的配置 | 重新执行第二部分 |
| `rejected ... non-fast-forward` | 远端有新内容本地没有 | 先执行 `git pull`，再 `git push` |
| `Authentication failed` | 登录失效 | 重新登录 GitHub 账号 |

---

## 每日工作流程总结（背下来）

```
cd Titanic          ← 进入仓库
# ...做你的工作，修改或新建文件...
git add .           ← 暂存
git commit -m "说明"  ← 提交
git push            ← 上传
```

按这个流程操作，不会出错。
