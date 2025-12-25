# 🚀 部署到GitHub Pages - 详细步骤

## 第一步：创建GitHub仓库

1. 访问 https://github.com/new
2. **Repository name**（仓库名称）：输入你喜欢的名字，例如 `my-portfolio` 或 `portfolio-site`
3. **Description**（描述）：可选，例如 "My Portfolio Website"
4. **Public**（公开）：选择 Public（必须选择公开才能免费使用GitHub Pages）
5. **不要勾选** "Add a README file"、"Add .gitignore"、"Choose a license"
6. 点击绿色的 **"Create repository"** 按钮

## 第二步：上传文件到GitHub

### 方法A：通过网页上传（最简单，推荐）

1. 创建仓库后，GitHub会显示一个页面，找到 **"uploading an existing file"** 链接，点击它
2. 或者直接访问：`https://github.com/你的用户名/仓库名/upload`
3. 将整个 `refikanadol_site_local` 文件夹中的所有文件拖拽到上传区域
   - 注意：不要上传整个文件夹，而是打开文件夹，选择里面的所有文件和子文件夹
4. 在页面底部填写：
   - **Commit message**：`Initial commit`
5. 点击绿色的 **"Commit changes"** 按钮

### 方法B：通过Git命令行（如果你熟悉Git）

打开 PowerShell 或 Git Bash，执行以下命令：

```bash
# 进入项目目录
cd "C:\Users\BrickC\Desktop\refikanadol_site_local"

# 添加远程仓库（替换为你的仓库地址）
git remote add origin https://github.com/你的用户名/仓库名.git

# 推送到GitHub
git branch -M main
git push -u origin main
```

**注意**：如果是第一次使用，可能需要：
- 安装 Git：https://git-scm.com/download/win
- 配置Git用户信息：
  ```bash
  git config --global user.name "你的名字"
  git config --global user.email "你的邮箱"
  ```

## 第三步：启用GitHub Pages

1. 在GitHub仓库页面，点击右上角的 **"Settings"**（设置）
2. 在左侧菜单中找到并点击 **"Pages"**
3. 在 **"Source"** 部分：
   - 选择 **"Deploy from a branch"**
   - **Branch** 选择 `main`（或 `master`）
   - **Folder** 选择 `/ (root)`
4. 点击 **"Save"** 按钮
5. 等待1-2分钟，GitHub会显示你的网站地址

## 第四步：访问你的网站

部署成功后，你的网站地址格式为：
```
https://你的GitHub用户名.github.io/仓库名/
```

例如：
- 如果你的用户名是 `brickchow`，仓库名是 `portfolio`
- 那么网站地址就是：`https://brickchow.github.io/portfolio/`

## ⚠️ 重要提示

1. **首次部署可能需要5-10分钟**，请耐心等待
2. **如果访问404**，检查：
   - 仓库是否设置为 Public（公开）
   - Pages设置是否正确
   - 文件是否都上传成功
   - 等待几分钟后重试

3. **文件大小限制**：
   - GitHub建议单文件不超过100MB
   - 如果视频文件太大，建议压缩后再上传

4. **更新网站**：
   - 修改文件后，重新上传到GitHub
   - 或者使用Git命令：`git add .` → `git commit -m "更新"` → `git push`

## 🎉 完成！

部署成功后，你就可以通过网址访问你的网站了！

如果遇到任何问题，可以：
- 查看GitHub Pages文档：https://docs.github.com/en/pages
- 检查仓库的Actions标签页，查看部署状态

