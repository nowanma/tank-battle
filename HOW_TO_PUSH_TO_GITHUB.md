# 如何将坦克大战游戏推送到GitHub

## 步骤1：在GitHub上创建新仓库

1. 登录到您的GitHub账户
2. 点击右上角的 "+" 号，选择 "New repository"
3. 输入仓库名称（例如：tank-war-game）
4. 选择 "Public" 或 "Private"
5. 不要勾选 "Initialize this repository with a README"
6. 点击 "Create repository"

## 步骤2：推送本地代码到GitHub

在您的本地终端中执行以下命令：

```bash
# 添加远程仓库（请替换为您的实际仓库地址）
git remote add origin https://github.com/您的用户名/tank-war-game.git

# 推送代码到GitHub
git push -u origin main
```

## 替代方案：使用GitHub CLI

如果您安装了GitHub CLI，可以使用以下命令：

```bash
# 初始化仓库
gh repo create tank-war-game --public --description "Tank War Game in HTML/CSS/JS"

# 推送代码
git push -u origin main
```

## 注意事项

1. 在执行 `git remote add` 命令时，请确保使用您在GitHub上创建的实际仓库URL
2. 如果您之前已经创建过远程仓库，可能需要先删除再重新添加：
   ```bash
   git remote remove origin
   git remote add origin https://github.com/您的用户名/tank-war-game.git
   ```
3. 如果遇到权限问题，请确保您的SSH密钥已正确配置，或者使用HTTPS方式

## 验证推送

推送完成后，您可以访问您的GitHub仓库页面确认文件已成功上传。

## 项目结构

您的项目包含以下文件：
- `tank-war.html` - 主游戏文件
- `README.md` - 项目说明文档

这样，您就成功地将坦克大战游戏上传到了GitHub！