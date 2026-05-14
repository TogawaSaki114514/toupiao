# 部署指南

## 快速部署选项

### 1. GitHub Pages (推荐)

**步骤1: 创建GitHub仓库**
1. 登录您的GitHub账号
2. 点击"New repository"
3. 填写仓库名称（如 `student-voting-app`）
4. 选择公开仓库
5. 点击"Create repository"

**步骤2: 上传文件**
1. 下载项目文件到本地
2. 使用Git命令上传：
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/您的用户名/student-voting-app.git
git push -u origin main
```
3. 或直接在GitHub网页上传文件

**步骤3: 启用GitHub Pages**
1. 进入仓库设置
2. 找到"Pages"选项
3. 在"Source"下拉菜单中选择"main"分支
4. 点击"Save"
5. 等待几分钟，GitHub会提供访问链接

### 2. Netlify (最简单)

**步骤1: 访问Netlify**
- 前往 [Netlify官网](https://app.netlify.com/)
- 注册或登录账号

**步骤2: 拖放部署**
1. 点击"Add new site" → "Deploy manually"
2. 将项目文件夹拖放到上传区域
3. 等待部署完成

**步骤3: 获取链接**
- Netlify会自动生成一个随机域名
- 可以在"Domain settings"中添加自定义域名

### 3. Vercel

**步骤1: 访问Vercel**
- 前往 [Vercel官网](https://vercel.com/)
- 使用GitHub账号登录

**步骤2: 导入项目**
1. 点击"New Project"
2. 选择您的GitHub仓库
3. 点击"Import"

**步骤3: 部署**
- Vercel会自动检测项目类型
- 点击"Deploy"开始部署
- 部署完成后获取访问链接

### 4. 传统Web服务器

**步骤1: 准备服务器**
- 确保服务器已安装Web服务器软件（Apache/Nginx）
- 配置好域名和SSL证书

**步骤2: 上传文件**
- 使用FTP或SFTP工具上传项目文件
- 上传到网站根目录或子目录

**步骤3: 配置服务器**
- 确保服务器支持静态HTML文件
- 无需特殊配置，直接访问即可

## 部署后配置

### 1. 修改管理员密码
编辑 `admin.html` 文件，找到登录验证代码：
```javascript
if (username === 'admin' && password === 'admin') {
  // 修改为您的安全密码
}
```

### 2. 自定义作品数据
编辑 `index.html` 文件，找到 `works` 数组，修改作品数据：
```javascript
const works = [
  {
    id: 1,
    title: '您的作品标题',
    author: '作者姓名',
    class: '班级',
    image: '图片URL',
    description: '作品描述'
  },
  // 更多作品...
];
```

### 3. 自定义等级配置
编辑 `index.html` 文件，找到 `levels` 数组：
```javascript
const levels = [
  { name: '夯', minScore: 9, maxScore: 10, color: '#FF0000' },
  // 其他等级...
];
```

## 访问地址

部署完成后，您可以通过以下地址访问：

- **用户端**: `http://您的域名/index.html`
- **管理后台**: `http://您的域名/admin.html`

## 数据说明

- 应用使用浏览器localStorage存储数据
- 每个用户的数据独立存储在自己的浏览器中
- 如需多用户共享数据，需要添加后端服务器
- 定期使用后台的"导出CSV"功能备份数据

## 故障排除

### 问题1: 页面无法访问
- 检查文件路径是否正确
- 确认服务器配置无误
- 查看浏览器控制台错误信息

### 问题2: 数据不显示
- 检查浏览器是否支持localStorage
- 确认没有清除浏览器缓存
- 尝试刷新页面或重新登录

### 问题3: 投票不生效
- 确认每个用户只能投一次票的限制
- 检查JavaScript控制台是否有错误
- 尝试清除浏览器缓存后重新测试

## 安全建议

1. **修改默认管理员密码**
2. **定期备份数据**
3. **限制后台访问IP**（如使用Nginx/Apache配置）
4. **考虑添加验证码防止刷票**

## 扩展建议

如果您需要更强大的功能，可以考虑：

1. **添加后端API**：使用Node.js + Express构建
2. **数据库存储**：使用MySQL/MongoDB替代localStorage
3. **用户系统**：实现完整的用户注册登录
4. **实时同步**：使用WebSocket实现数据实时更新

---

部署成功后，您就拥有了一个功能完整的学生作品投票系统！ 🎉