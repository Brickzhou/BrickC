# Portfolio Website

个人作品集网站

## 功能特点

- 响应式设计，支持桌面和移动端
- 视频轮播展示
- 背景音乐播放
- 现代化UI设计

## 文件结构

```
refikanadol_site_local/
├── index.html          # 主页
├── assets/            # 资源文件
│   ├── css/           # 样式文件
│   ├── js/            # JavaScript文件
│   ├── media/         # 媒体文件
│   └── music/         # 背景音乐
├── content/           # 内容文件
│   └── website/       # 网站视频
└── README.md          # 说明文件
```

## GitHub Pages 部署说明

### 方法一：通过GitHub网页界面（推荐）

1. **创建GitHub仓库**
   - 访问 https://github.com/new
   - 仓库名称：`your-portfolio`（或你喜欢的名字）
   - 选择 Public（公开）
   - 不要勾选"Initialize this repository with a README"
   - 点击"Create repository"

2. **上传文件**
   - 在仓库页面点击"uploading an existing file"
   - 将所有文件拖拽上传
   - 提交信息填写："Initial commit"
   - 点击"Commit changes"

3. **启用GitHub Pages**
   - 进入仓库 Settings
   - 左侧菜单找到 Pages
   - Source 选择 "Deploy from a branch"
   - Branch 选择 "main" 或 "master"，文件夹选择 "/ (root)"
   - 点击 Save
   - 等待几分钟，访问地址：`https://你的用户名.github.io/仓库名/`

### 方法二：通过Git命令行

```bash
# 1. 初始化仓库（已完成）
git init

# 2. 添加所有文件
git add .

# 3. 提交
git commit -m "Initial commit"

# 4. 添加远程仓库（替换为你的仓库地址）
git remote add origin https://github.com/你的用户名/仓库名.git

# 5. 推送到GitHub
git branch -M main
git push -u origin main
```

然后在GitHub仓库设置中启用Pages（参考方法一的第3步）

## 注意事项

- 确保所有资源文件路径正确
- 视频文件较大，建议压缩后上传
- 背景音乐文件需要放在 `assets/music/` 文件夹
- GitHub Pages 免费版有文件大小限制（单文件建议不超过100MB）

## 访问地址

部署成功后，你的网站地址将是：
`https://你的GitHub用户名.github.io/仓库名/`

例如：`https://brickchow.github.io/portfolio/`

