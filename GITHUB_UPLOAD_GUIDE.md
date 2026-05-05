# 推送到 GitHub 指南

## 方式一：在 GitHub 网页直接上传（最简单，无需安装任何软件）

1. 打开浏览器，访问：https://github.com/new
2. 填写：
   - Repository name：`workbuddy-the-talk`
   - 选择 **Public**
   - **不要** 勾选 "Add a README file"（我们已经有了）
   - 点击 **Create repository**
3. 创建成功后，点击页面中的 **"uploading an existing file"** 链接
4. 把 `F:\Skill\焦虑\workbuddy-the-talk\` 目录下的所有文件拖进去
5. Commit message 填写：`Initial commit: The Talk Skill v1.0.0`
6. 点击 **Commit changes**

---

## 方式二：安装 Git 后推送（推荐，以后更新方便）

### 第一步：安装 Git
访问：https://git-scm.com/download/win
下载并安装，全程默认选项即可。

安装完成后，重启 PowerShell，验证：
```powershell
git --version
```

### 第二步：配置 Git（首次使用需要）
```powershell
git config --global user.name "你的名字"
git config --global user.email "你的GitHub邮箱"
```

### 第三步：创建 GitHub Personal Access Token
1. 访问：https://github.com/settings/tokens/new
2. Note 填写：`workbuddy-the-talk`
3. Expiration 选择：`90 days`
4. 勾选 `repo`（全部子选项自动勾选）
5. 点击页面底部 **Generate token**
6. **复制生成的 token**（只显示一次！）

### 第四步：在本地初始化并推送
打开 PowerShell，执行：

```powershell
cd "F:\Skill\焦虑\workbuddy-the-talk"
git init
git add .
git commit -m "Initial commit: The Talk Skill v1.0.0"
git remote add origin https://github.com/15224430211/workbuddy-the-talk.git
git push -u origin main
```

> 执行 `git push` 时会要求输入用户名和密码：
> - 用户名：`15224430211`
> - 密码：粘贴刚才复制的 **token**（不是 GitHub 登录密码）

---

## 上架 WorkBuddy Skill 市场

推送成功后：

1. 访问 WorkBuddy Skill 市场提交页面（在 WorkBuddy 设置 → Skills → 市场）
2. 填写：
   - Skill 名称：`The Talk`
   - GitHub 地址：`https://github.com/15224430211/workbuddy-the-talk`
   - 描述：「用脱口秀/相声演员的风格缓解职场焦虑，支持单演员、多演员同台、互动剧情三种模式。」
   - 标签：`焦虑缓解` `脱口秀` `情绪管理` `幽默疗法`
3. 提交审核

---

## 验证仓库是否创建成功

浏览器访问：
`https://github.com/15224430211/workbuddy-the-talk`

能看到 README 就说明成功了！
