# blog

[![Build Status](https://github.com/ryuuinc/blog/actions/workflows/hexo.yml/badge.svg)](https://github.com/ryuuinc/blog/actions)

## 使用

GitHub Actions 会自动安装当时最新的稳定版 pnpm。

### 安装和更新 pnpm（Windows PowerShell）

参考 [pnpm 官方安装文档](https://pnpm.io/installation)，在 PowerShell 中执行：

```powershell
irm https://get.pnpm.io/ps1 | iex
```

安装或更新完成后重新打开 PowerShell，确认版本并启动博客：

```powershell
pnpm --version
pnpm install
pnpm start
```

以后更新 pnpm 同样执行：

```powershell
irm https://get.pnpm.io/ps1 | iex
```

### 常用命令

```powershell
pnpm build
pnpm format
pnpm format:check
```

## 部署

推送到 `master` 后由 GitHub Actions 自动部署。部署需要在 `Actions secrets` 中添加：

```text
SERVER_IP=x.x.x.x
SERVER_PORT=<PORT>
SERVER_KEY=xxxx
SSH_KNOWN_HOSTS=[x.x.x.x]:<PORT> ssh-ed25519 AAAA...
```

其中：

- `SERVER_KEY` 是部署私钥，用于服务器验证 GitHub Actions。
- `SSH_KNOWN_HOSTS` 是服务器 Ed25519 host public key，用于 GitHub Actions 验证服务器身份；填入 Secret 时不要添加外层引号。
- `SSH_KNOWN_HOSTS` 格式按端口区分：
  1. 端口为 `22`：`x.x.x.x ssh-ed25519 AAAA...`
  2. 高位端口：`[x.x.x.x]:<PORT> ssh-ed25519 AAAA...`

在 Windows PowerShell 中获取服务器 host key：

```powershell
ssh-keyscan -t ed25519 -p <PORT> <SERVER_IP> 2>$null
```

端口为 `22` 时可以省略 `-p`：

```powershell
ssh-keyscan -t ed25519 <SERVER_IP> 2>$null
```

建议先核对指纹。本地计算扫描结果的指纹：

```powershell
ssh-keyscan -t ed25519 -p <PORT> <SERVER_IP> 2>$null | ssh-keygen -lf -
```

再到服务器上核对：

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

确认指纹一致后，将 `ssh-keyscan` 输出的完整一行填入 `SSH_KNOWN_HOSTS` Secret。
