# 将代码上传到GitHub的步骤指南

## 前提条件
1. 安装Git：[下载Git](https://git-scm.com/downloads)
2. 注册GitHub账号：[GitHub官网](https://github.com/)

## 步骤1：初始化Git仓库

在代码所在目录执行以下命令：

```bash
git init
```

## 步骤2：配置Git用户信息

```bash
git config --global user.name "fxq945000-creator"
git config --global user.email "fxq945000@gmail.com"
```

## 步骤3：添加文件到暂存区

```bash
git add .  # 添加所有文件
git add cs.txt  # 或者只添加特定文件
```

## 步骤4：提交文件

```bash
git commit -m "首次提交"  # 引号内是提交信息
```

## 步骤5：在GitHub上创建仓库

1. 登录GitHub
2. 点击右上角的"+"号，选择"New repository"
3. 填写仓库名称（如"Tool3"）
4. 选择仓库类型（公开或私有）
5. 点击"Create repository"

## 步骤6：关联本地仓库和GitHub仓库

```bash
git remote add origin https://github.com/你的用户名/你的仓库名.git
```

## 步骤7：推送到GitHub

```bash
git push -u origin master  # 或者main分支（取决于GitHub默认分支设置）
```

## 常见问题

### 1. 忘记配置用户信息

```bash
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub邮箱"
```

### 2. 推送到GitHub时需要输入用户名和密码

GitHub现在使用令牌(Token)代替密码，你需要生成一个个人访问令牌：
- 登录GitHub，点击右上角头像 → Settings → Developer settings → Personal access tokens → Generate new token
- 选择repo权限
- 生成令牌后，在Git推送时使用令牌作为密码

### 3. 分支名称问题

如果GitHub默认分支是main而不是master，可以执行：

```bash
git branch -M main
git push -u origin main
```

## 更多资源

- [Git官方文档](https://git-scm.com/doc)
- [GitHub帮助文档](https://help.github.com/)