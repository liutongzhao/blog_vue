# 一.git的基本命令使用

* 拉取项目

```
git clone https://github.com/liutongzhao/blog_vue.git
```

* 查看分支

```
# 查看本地分支（当前分支前面会有 * 号）
git branch
# 查看所有分支（包括远程分支）
git branch -a
# 查看当前详细状态（包含所在分支、是否有修改未提交等）
git status
```

* 切换分支

```
# 切换到已存在的 dev 分支
git checkout dev
# 或者使用较新的命令（推荐）
git switch dev

# 创建并切换到一个新分支（例如 feature-login）
git checkout -b feature-login
# 或者
git switch -c feature-login
```

* 拉取分支

```
git pull origin main
```

* 执行合并

```
git merge feature-login
```

* 推送到远程

```
git push origin main
```
