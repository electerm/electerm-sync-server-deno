<h1 align="center" style="padding-top: 60px;padding-bottom: 40px;">
    <a href="https://electerm.org">
        <img src="https://github.com/electerm/electerm-resource/raw/master/static/images/electerm.png", alt="" />
    </a>
</h1>

[English](README.md) | [中文](README_CN.md)

# Deno Electerm 同步服务器


一个使用 SQLite 数据库的简单而可靠的 Electerm 数据同步服务器，使用 Deno 实现。

## 功能特性

- 🚀 快速可靠的 SQLite 数据库存储
- 🔐 基于 JWT 的身份验证
- 📊 用户友好的日志记录和监控
- 🧪 内置健康检查和连接测试
- 🔧 易于使用环境变量进行配置

## 快速开始

### 先决条件

- Deno 1.x+（推荐从 [deno.com](https://deno.com/) 安装）

### 安装

```bash
git clone https://github.com/electerm/electerm-sync-server-deno.git
cd electerm-sync-server-deno
```

### 配置

1. 复制示例环境文件：

   ```bash
   cp sample.env .env
   ```

2. 编辑 `.env` 文件并设置您的配置：

   ```env
   # 服务器配置
   PORT=7837
   HOST=127.0.0.1

   # 身份验证（在生产环境中更改这些！）
   JWT_SECRET=your-super-secure-jwt-secret-here-make-it-long-and-random
   JWT_USERS=user1,user2,user3

   # 可选：自定义数据库路径（默认为 data.db）
   # DB_PATH=/path/to/your/database.db
   ```

### 运行服务器

```bash
deno task start
```

您应该看到如下输出：

```text
🚀 Starting Electerm Sync Server...
📍 Server will run at: http://127.0.0.1:7837
🔐 JWT Secret: ✓ Configured
👥 JWT Users: 3 users configured
💾 Storage: SQLite (data.db)

📖 Usage Instructions:
1. In Electerm, go to Settings > Sync
2. Set Custom Sync Server:
   - Server URL: http://127.0.0.1:7837/api/sync
   - JWT Secret: (copy from your .env file)
   - User Name: (one of the JWT_USERS from your .env file)

🧪 Test endpoint: http://127.0.0.1:7837/test

✅ Server is now running and ready to accept connections!
🌐 API endpoints:
   GET  /api/sync - Read sync data
   PUT  /api/sync - Write sync data
   POST /api/sync - Test connection
   GET  /test     - Health check
```

## 在 Electerm 中使用

1. 打开 Electerm
2. 转到 **设置** → **同步**
3. 选择 **自定义同步服务器**
4. 填写：
   - **服务器 URL**：`http://your-server-ip:7837/api/sync`
   - **JWT 密钥**：从您的 `.env` 文件的 `JWT_SECRET` 复制
   - **用户名**：`JWT_USERS` 中列出的用户之一（例如 `user1`）

## API 端点

| 方法 | 端点 | 描述 |
|------|------|------|
| GET | `/api/sync` | 为已认证用户检索同步数据 |
| PUT | `/api/sync` | 为已认证用户存储同步数据 |
| POST | `/api/sync` | 测试连接（返回 "test ok"） |
| GET | `/test` | 健康检查（返回 "ok"） |

所有 `/api/sync` 端点都需要 JWT 身份验证。

## 测试

### 运行单元测试

```bash
deno task test
```

### 手动测试

1. **健康检查**：

   ```bash
   curl http://127.0.0.1:7837/test
   # 应该返回："ok"
   ```

2. **连接测试**（需要 JWT 令牌）：

   ```bash
   # 生成 JWT 令牌（您可以使用在线 JWT 工具或编写脚本）
   curl -X POST http://127.0.0.1:7837/api/sync \
     -H "Authorization: Bearer YOUR_JWT_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{}'
   # 应该返回："test ok"
   ```

## 配置选项

| 变量 | 默认值 | 描述 |
|------|--------|------|
| `PORT` | `7837` | 服务器端口 |
| `HOST` | `127.0.0.1` | 服务器主机/IP |
| `JWT_SECRET` | *必需* | JWT 签名的密钥 |
| `JWT_USERS` | *必需* | 允许用户的逗号分隔列表 |
| `DB_PATH` | `data.db` | SQLite 数据库文件路径 |

## 故障排除

### 服务器无法启动

- 检查端口 7837 是否已被使用：`lsof -i :7837`
- 验证 Deno 版本：`deno --version`（应该是 1.x+）
- 检查 `.env` 文件是否存在并包含必需变量

### 身份验证问题

- 验证 `JWT_SECRET` 在服务器和 Electerm 中匹配
- 检查用户名是否在 `JWT_USERS` 列表中
- 确保 JWT 令牌未过期

### 数据库问题

- 检查数据库文件位置的写入权限
- 如果使用自定义位置，验证 `DB_PATH`

### 连接问题

- 测试基本连接：`curl http://127.0.0.1:7837/test`
- 检查防火墙设置
- 验证 HOST 设置允许外部连接（使用 `0.0.0.0` 接受来自任何接口的连接）

## 自定义数据存储

服务器默认使用 SQLite，但您可以通过创建具有 `read` 和 `write` 函数的新模块来实现自定义存储。请参阅 `src/file-store.ts` 以获取接口。

自定义存储示例：

```typescript
async function read(req: Request): Promise<Response> {
  // 您的读取逻辑在这里
}

async function write(req: Request): Promise<Response> {
  // 您的写入逻辑在这里
}

export { read, write }
```

## 生产部署

- 将 `JWT_SECRET` 更改为长随机字符串
- 在 `JWT_USERS` 中使用强且唯一的用户名
- 考虑使用反向代理（nginx）进行 SSL
- 设置 `HOST=0.0.0.0` 以接受来自任何接口的连接
- 使用环境变量而不是 `.env` 文件存储密钥
- 定期备份 `data.db` 文件

## 其他语言的同步服务器

[自定义同步服务器文档](https://github.com/electerm/electerm/wiki/Custom-sync-server)

## 关于 electerm

electerm 是一款开源终端，支持 SSH、SFTP、Telnet、串口、RDP、VNC、Spice 和 FTP (Linux, Mac, Windows, Android, HarmonyOS, iOS)。

<p>
  <a href="https://electerm.org/zh-cn/#windows"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/windows.svg" width="104" alt="下载 Windows 版"></a>
  <a href="https://electerm.org/zh-cn/#mac"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/mac.svg" width="104" alt="下载 macOS 版"></a>
  <a href="https://electerm.org/zh-cn/#linux"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/linux.svg" width="104" alt="下载 Linux 版"></a>
  <a href="https://electerm.org/zh-cn/#android"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/android.svg" width="104" alt="下载 Android 版"></a>
  <a href="https://electerm.org/zh-cn/#harmony"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/harmony.svg" width="104" alt="下载 HarmonyOS 版"></a>
  <a href="https://electerm.org/zh-cn/#ios"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/ios.svg" width="104" alt="下载 iOS 版"></a>
</p>

<p>
  <a href="https://electerm.org/zh-cn/#windows-win7">Windows&nbsp;7</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#mac">macOS&nbsp;10.15+</a>
  &emsp;
  <a href="https://electerm.org/zh-cn/#linux-x86_64_legacy">Ubuntu&nbsp;18.04</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#linux-x86_64_legacy">UOS</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#linux-x86_64_legacy">麒&#8288;麟</a>
  &emsp;
  <a href="https://electerm.org/zh-cn/#linux-loong64">龙&#8288;芯</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#linux-riscv64">RISC&#8209;V</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#linux-ppc64le">PowerPC</a>
</p>

<p>
  <a href="https://electerm.org">主页</a> ·
  <a href="https://docs.electerm.org">文档</a> ·
  <a href="https://theme.electerm.org">主题</a> ·
  <a href="https://github.com/electerm/electerm-web-docker">Docker</a> ·
  <a href="https://demo.electerm.org">在线演示</a> ·
  <a href="https://www.microsoft.com/store/apps/9NCN7272GTFF">微软商店</a> ·
  <a href="https://apps.apple.com/us/app/electerm/id6792971552">App&nbsp;Store</a> ·
  <a href="https://play.google.com/store/apps/details?id=org.electerm.electerm">Google&nbsp;Play</a> ·
  <a href="https://appgallery.huawei.com/app/detail?id=org.electerm.electerm">华&#8288;为&#8288;应&#8288;用&#8288;市&#8288;场</a> ·
  <a href="https://snapcraft.io/electerm">Snap&nbsp;商店</a>
  <br>
  <a href="https://repos.electerm.org/deb">deb&nbsp;仓库</a> ·
  <a href="https://repos.electerm.org/rpm">rpm&nbsp;仓库</a> ·
  <a href="https://github.com/electerm/electerm-android">Android</a> ·
  <a href="https://github.com/electerm/electerm-harmony">鸿蒙</a>
</p>

<div>🌐 <strong><a href="https://cloud.electerm.org">electerm 在线版</a></strong> — 公共免费在线 electerm 应用</div>
<div>🤖 <strong><a href="https://ai.electerm.org">electerm AI</a></strong> — 免费为 electerm 用户提供 AI</div>
<div>💻 <strong><a href="https://github.com/electerm/electerm-web">electerm-web</a></strong> — 运行于浏览器(支持移动设备)的 web app 版本</div>

## 许可证

MIT
