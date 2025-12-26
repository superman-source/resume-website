# 张三个人简历网站

## 项目简介

这是一个为全栈开发工程师张三设计的专业个人简历网站。网站采用现代化的响应式设计，支持各种设备访问，包含个人信息、教育背景、工作经历、技能展示、获奖情况和联系方式等完整内容。

## 技术特性

- **响应式设计** - 完美适配桌面、平板和移动设备
- **现代化UI** - 使用CSS3动画和渐变效果
- **交互体验** - 平滑滚动、悬浮效果、进度条动画
- **移动优化** - 专门的移动端适配和触摸优化
- **性能优化** - 优化的CSS和JavaScript，快速加载

## 文件结构

```
web/
├── index.html          # 主页面文件
├── css/
│   └── style.css       # 样式文件
├── js/
│   └── script.js       # 交互功能
├── images/             # 图片资源文件夹
│   ├── README.md       # 图片使用说明
│   ├── photo.jpg       # 个人照片（需替换）
│   ├── project1.jpg    # 项目截图1（需替换）
│   ├── project2.jpg    # 项目截图2（需替换）
│   ├── project3.jpg    # 项目截图3（需替换）
│   ├── certificate1.jpg # 获奖证书1（需替换）
│   ├── certificate2.jpg # 获奖证书2（需替换）
│   └── *-placeholder.svg # 占位符文件
└── README.md           # 项目说明文件（本文件）
```

## 内容更新指南

### 个人信息更新

编辑 `index.html` 文件中的以下部分：

#### 1. 基本信息
```html
<!-- 个人信息部分 -->
<div class="personal-info-grid">
    <span class="info-label">姓名：</span>
    <span class="info-value">张三</span>
    <span class="info-label">职位：</span>
    <span class="info-value">全栈开发工程师</span>
    <span class="info-label">电话：</span>
    <span class="info-value">138-0000-0000</span>
    <span class="info-label">邮箱：</span>
    <span class="info-value">zhangsan@example.com</span>
    <span class="info-label">地址：</span>
    <span class="info-value">北京市朝阳区</span>
</div>
```

#### 2. 教育背景
```html
<!-- 教育经历部分 -->
<div class="timeline-item">
    <div class="timeline-date">2018.09 - 2022.06</div>
    <div class="timeline-content">
        <h3>计算机科学与技术学士</h3>
        <h4>北京大学</h4>
        <p>GPA: 3.8/4.0</p>
    </div>
</div>
```

#### 3. 工作经历
```html
<!-- 工作经验部分 -->
<div class="experience-card">
    <h3>高级前端开发工程师</h3>
    <h4>阿里巴巴 | 2022.07 - 至今</h4>
    <ul>
        <li>负责电商平台前端架构设计与开发</li>
        <li>使用React、Vue等技术栈构建高性能应用</li>
        <li>优化页面加载速度，提升用户体验30%</li>
    </ul>
</div>
```

#### 4. 技能更新
```html
<!-- 技能部分 -->
<div class="skill-item">
    <span class="skill-name">JavaScript</span>
    <div class="skill-progress">
        <div class="progress-bar" data-percentage="90"></div>
    </div>
    <span class="skill-level">90%</span>
</div>
```

#### 5. 获奖情况
```html
<!-- 获奖部分 -->
<div class="award-item">
    <div class="award-icon">🏆</div>
    <div class="award-content">
        <h3>优秀毕业生</h3>
        <p>北京大学 | 2022年</p>
    </div>
</div>
```

### 图片替换指南

1. **个人照片** (`images/photo.jpg`)
   - 建议尺寸：300x300px
   - 格式：JPG 或 PNG
   - 建议使用专业头像照片

2. **项目截图** (`images/project1.jpg`, `images/project2.jpg`, `images/project3.jpg`)
   - 建议尺寸：600x400px
   - 格式：JPG 或 PNG
   - 选择最能体现项目特点的截图

3. **获奖证书** (`images/certificate1.jpg`, `images/certificate2.jpg`)
   - 建议尺寸：400x300px
   - 格式：JPG 或 PNG
   - 确保证书文字清晰可见

### 样式自定义

编辑 `css/style.css` 文件可以自定义：

#### 主题颜色
```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --accent-color: #f093fb;
    --text-color: #333;
    --text-light: #666;
    --bg-color: #f8f9fa;
    --white: #ffffff;
    --border-color: #e0e0e0;
}
```

#### 字体设置
```css
body {
    font-family: 'Arial', 'Helvetica', 'Microsoft YaHei', sans-serif;
}
```

## 部署指南

### 方式一：GitHub Pages（推荐）

1. **创建GitHub仓库**
   - 登录GitHub，创建新仓库
   - 仓库名建议：`resume-website` 或个人姓名
   - 设为Public（免费版只能部署公开项目）

2. **上传文件**
   - 将 `web` 文件夹内的所有文件上传到仓库根目录
   - 确保 `index.html` 在根目录

3. **启用GitHub Pages**
   - 进入仓库 Settings 页面
   - 找到 Pages 选项
   - Source 选择 "Deploy from a branch"
   - Branch 选择 "main" 或 "master"
   - 点击 Save

4. **访问网站**
   - 网站地址：`https://用户名.github.io/仓库名`
   - 首次部署可能需要几分钟生效

### 方式二：Netlify部署

1. **注册Netlify账户**
   - 访问 netlify.com
   - 使用GitHub账户登录

2. **连接GitHub仓库**
   - 点击 "New site from Git"
   - 选择GitHub，授权访问
   - 选择包含网站文件的仓库

3. **部署设置**
   - Build command: 留空
   - Publish directory: 根目录（/）
   - 点击 "Deploy site"

4. **自定义域名**
   - 在Site settings中可设置自定义域名
   - 支持免费子域名：xxx.netlify.app

### 方式三：Vercel部署

1. **注册Vercel账户**
   - 访问 vercel.com
   - 使用GitHub账户登录

2. **导入项目**
   - 点击 "New Project"
   - 导入GitHub仓库
   - Vercel会自动检测为静态网站

3. **部署**
   - 保持默认设置，点击 "Deploy"
   - 几分钟内完成部署

4. **访问网站**
   - 获得免费域名：xxx.vercel.app
   - 支持自定义域名

### 方式四：传统虚拟主机

1. **准备文件**
   - 将所有文件放在一个文件夹内
   - 确保 `index.html` 在根目录

2. **上传文件**
   - 使用FTP工具（如FileZilla）
   - 连接虚拟主机
   - 将文件上传到 `public_html` 或 `www` 目录

3. **域名设置**
   - 将域名指向虚拟主机IP地址
   - 配置DNS记录

### 部署注意事项

1. **文件路径**
   - 确保所有文件路径正确
   - 图片路径：`images/文件名.jpg`
   - CSS路径：`css/style.css`
   - JS路径：`js/script.js`

2. **性能优化**
   - 压缩图片文件大小
   - 启用Gzip压缩
   - 设置合适的缓存策略

3. **SEO优化**
   - 添加meta标签
   - 设置合适的页面标题
   - 添加结构化数据

4. **安全性**
   - 不要在代码中暴露个人信息
   - 定期更新依赖库
   - 使用HTTPS（现代浏览器要求）

## 浏览器兼容性

- Chrome 60+
- Firefox 60+
- Safari 12+
- Edge 79+
- iOS Safari 12+
- Android Chrome 60+

## 技术支持

如需技术支持或有任何问题，请联系开发者。

---

**注意**：本项目使用的占位符图片仅供演示，实际部署时，请替换为真实的个人照片和项目截图。