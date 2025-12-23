# 🚀 部署指南

## GitHub 仓库上传

项目已经配置好Git并创建了初始提交，现在需要推送到GitHub。

### 方法一：使用GitHub Desktop（推荐）

1. 打开 **GitHub Desktop** 应用
2. 点击 `File` -> `Add Local Repository`
3. 选择项目路径：`/Users/zhangxueyang/Desktop/zxyspace_temp/zxyspace`
4. 点击 `Publish repository` 按钮
5. 确认仓库名称为 `zxyspace`
6. 点击 `Publish Repository` 完成上传

### 方法二：使用命令行（需要GitHub Token）

#### 步骤 1：创建 GitHub Personal Access Token

1. 访问：https://github.com/settings/tokens
2. 点击 `Generate new token` -> `Generate new token (classic)`
3. 设置以下权限：
   - ✅ `repo` (完整仓库访问权限)
   - ✅ `workflow` (如果需要GitHub Actions)
4. 点击 `Generate token`
5. **复制生成的token**（只显示一次！）

#### 步骤 2：推送代码

打开终端，执行：

```bash
cd /Users/zhangxueyang/Desktop/zxyspace_temp/zxyspace

# 使用token推送（将YOUR_TOKEN替换为你的实际token）
git push https://YOUR_TOKEN@github.com/ZxyGjwl/zxyspace.git main
```

或者配置token后推送：

```bash
# 设置远程仓库URL（包含token）
git remote set-url origin https://YOUR_TOKEN@github.com/ZxyGjwl/zxyspace.git

# 推送代码
git push -u origin main
```

### 方法三：使用SSH（如果已配置SSH密钥）

```bash
cd /Users/zhangxueyang/Desktop/zxyspace_temp/zxyspace

# 修改远程仓库为SSH地址
git remote set-url origin git@github.com:ZxyGjwl/zxyspace.git

# 推送代码
git push -u origin main
```

---

## 🌐 GitHub Pages 部署

上传成功后，可以启用GitHub Pages来在线预览网站：

### 步骤 1：启用 GitHub Pages

1. 访问仓库：https://github.com/ZxyGjwl/zxyspace
2. 点击 `Settings` 标签
3. 在左侧菜单找到 `Pages`
4. 在 `Source` 下拉菜单中选择 `main` 分支
5. 文件夹选择 `/ (root)`
6. 点击 `Save`

### 步骤 2：访问网站

等待约1-2分钟后，网站将部署到：

**https://zxygjwl.github.io/zxyspace/**

---

## 📝 当前仓库状态

✅ Git 仓库已初始化  
✅ 所有文件已添加到暂存区  
✅ 初始提交已创建  
✅ 远程仓库已配置：`https://github.com/ZxyGjwl/zxyspace.git`  
⏳ 等待推送到GitHub

---

## 🔄 后续更新

如果需要更新网站内容：

```bash
cd /Users/zhangxueyang/Desktop/zxyspace_temp/zxyspace

# 修改文件后
git add .
git commit -m "更新描述"
git push
```

GitHub Pages会自动更新网站内容。

---

## 📦 项目结构

```
zxyspace/
├── index.html          # 主页面
├── styles.css          # 样式表
├── script.js           # 交互脚本
├── README.md          # 项目说明
└── DEPLOY.md          # 部署指南（本文件）
```

---

## ⚠️ 注意事项

1. **Token安全**：不要将包含token的远程URL提交到代码中
2. **图片加载**：确保网络连接正常，网站使用Unsplash的CDN图片
3. **浏览器兼容**：推荐使用Chrome、Firefox、Safari等现代浏览器
4. **移动端**：网站已优化移动端显示

---

## 🎉 完成！

按照以上任一方法完成推送后，你的青岛四日游网站将成功部署到GitHub！

