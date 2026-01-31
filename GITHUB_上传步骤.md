# 上传到 GitHub 的步骤

本地已经完成：`git init`、首次提交。

## 1. 在 GitHub 上新建仓库

1. 打开 https://github.com/new
2. **Repository name** 填：`snake-game`（或你喜欢的名字）
3. 选择 **Public**
4. **不要**勾选 "Add a README file"（本地已有代码）
5. 点击 **Create repository**

## 2. 在终端执行（把 `你的用户名` 换成你的 GitHub 用户名）

```bash
cd /home/listar/snake-game

# 添加远程仓库（替换 你的用户名 为你的 GitHub 用户名）
git remote add origin https://github.com/你的用户名/snake-game.git

# 可选：把分支名改为 main（GitHub 默认）
git branch -M main

# 推送到 GitHub
git push -u origin main
```

如果仓库名不是 `snake-game`，把上面命令里的 `snake-game` 改成你创建的仓库名。

## 3. 使用 SSH（如果你已配置 SSH 密钥）

```bash
git remote add origin git@github.com:你的用户名/snake-game.git
git branch -M main
git push -u origin main
```

推送时如果提示登录，按提示在浏览器中完成 GitHub 登录即可。
