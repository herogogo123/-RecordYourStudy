# 📚 学习记录打卡程序

一个使用 Go 语言开发的学习记录管理系统，支持在手机端和电脑端使用。

## ✨ 功能特点

- 📝 记录每天的学习日期和内容
- 📊 统计总记录数和本月记录数
- ✏️ 编辑和删除已有记录
- 📱 响应式设计，完美支持手机和电脑访问
- 💾 使用 SQLite 数据库，轻量级且无需额外配置
- 🎨 美观的渐变色界面设计

## 🚀 快速开始

### 前置要求

- Go 1.21 或更高版本

### 安装步骤

1. **初始化依赖**

```bash
go mod tidy
```

2. **运行程序**

```bash
go run main.go
```

或者先编译再运行：

```bash
# Windows
go build -o study-tracker.exe
study-tracker.exe

# Linux/Mac
go build -o study-tracker
./study-tracker
```

3. **访问应用**

- **电脑端访问**: 打开浏览器访问 `http://localhost:8080`
- **手机端访问**: 
  1. 确保手机和电脑在同一个局域网内
  2. 查看电脑的IP地址（命令：`ipconfig`）
  3. 在手机浏览器中访问 `http://你的电脑IP:8080`

### Windows 快速启动

双击运行 `启动.bat` 文件即可启动程序。

## 📱 如何在手机上使用

### 方法1：局域网访问（推荐）

1. 启动程序后，会显示类似这样的信息：
   ```
   服务器启动成功！
   本地访问: http://localhost:8080
   手机访问: http://你的电脑IP地址:8080
   ```

2. 在电脑上查看IP地址：
   - Windows: 打开命令提示符，输入 `ipconfig`，查看 IPv4 地址
   - Mac/Linux: 终端输入 `ifconfig` 或 `ip addr`

3. 在手机浏览器输入: `http://你的IP地址:8080`

### 方法2：添加到手机主屏幕

在手机浏览器访问后，可以将网页添加到主屏幕，像APP一样使用：

- **iPhone Safari**: 点击分享按钮 → 添加到主屏幕
- **Android Chrome**: 点击菜单 → 添加到主屏幕

## 💡 使用说明

1. **添加记录**: 选择日期，输入学习内容，点击"保存记录"
2. **查看记录**: 所有记录按日期倒序显示在下方
3. **编辑记录**: 点击记录的"编辑"按钮，修改后保存
4. **删除记录**: 点击"删除"按钮，确认后删除
5. **统计信息**: 页面顶部显示总记录数和本月记录数

## 📂 项目结构

```
打卡程序/
├── main.go          # 主程序文件
├── go.mod           # Go 模块文件
├── study.db         # SQLite 数据库文件（运行后自动生成）
├── static/          # 静态文件目录
│   └── index.html   # 前端页面
├── 启动.bat         # Windows 快速启动脚本
└── README.md        # 说明文档
```

## 🔧 自定义配置

### 修改端口

默认端口是 8080，如需修改，可以设置环境变量：

```bash
# Windows PowerShell
$env:PORT="3000"
go run main.go

# Linux/Mac
PORT=3000 go run main.go
```

## 📝 API 接口

- `GET /api/records` - 获取所有记录
- `POST /api/add` - 添加新记录
- `PUT /api/update` - 更新记录
- `DELETE /api/delete?id=<id>` - 删除记录

## 🛠️ 技术栈

- **后端**: Go (标准库 net/http)
- **数据库**: SQLite (modernc.org/sqlite)
- **前端**: HTML5 + CSS3 + JavaScript (原生)

## 📦 数据备份

数据存储在 `study.db` 文件中，建议定期备份此文件。

## ❓ 常见问题

**Q: 手机无法访问？**
A: 请确保：
- 手机和电脑在同一个局域网（连接同一个WiFi）
- 防火墙允许 8080 端口访问
- 使用正确的电脑IP地址

**Q: 如何让外网也能访问？**
A: 需要配置端口转发或使用内网穿透工具（如 ngrok, frp 等）

**Q: 数据会丢失吗？**
A: 数据保存在本地 SQLite 数据库中，只要不删除 `study.db` 文件就不会丢失

## 📄 许可证

MIT License

## 🤝 贡献

欢迎提交问题和改进建议！

---

祝你学习愉快！💪
