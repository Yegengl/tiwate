---
name: github-acceleration
description: >
  当 GitHub 连接超时、访问缓慢或 git 操作失败时（如 curl 超时、git clone 失败、HTTP 502/503），
  自动配置 hosts 文件加速 GitHub 访问。
  通过解析最快 CDN IP 并写入 Windows hosts 文件来绕过 DNS 污染和慢速节点。
  适用于 github.com、api.github.com、codeload.github.com、raw.githubusercontent.com 等域名。
---

# GitHub 加速 Skill

## 触发条件

当用户遇到以下情况时触发：
- `git clone/fetch/pull` 超时或极慢
- `curl https://github.com` 超时（>10s）
- HTTP 502/503 错误
- 用户明确说"GitHub 慢"或"GitHub 连不上"

## 工作流程

### 1. 诊断当前连接状况

```bash
# 测试 GitHub 连通性
curl -s -o /dev/null -w "HTTP %{http_code} %{time_total}s (connect: %{time_connect}s)\n" --connect-timeout 10 https://github.com

# 检查当前 hosts 配置
powershell -Command "Get-Content 'C:\Windows\System32\drivers\etc\hosts' | Select-String 'github'"

# 检查 git 代理配置
git config --global --list | grep proxy
```

### 2. 解析域名获取当前 IP

```bash
for domain in github.com api.github.com codeload.github.com raw.githubusercontent.com; do
  echo "=== $domain ==="
  nslookup "$domain" 2>&1
done
```

### 3. 测试各 IP 的 TCP 连接延迟（关键步骤）

```bash
# 收集所有 IP 后测试 443 端口连接时间
for ip in <IP_LIST>; do
  result=$(curl -s -o /dev/null -w "$ip => HTTP %{http_code} %{time_total}s (connect: %{time_connect}s)\n" --connect-timeout 5 -k "https://$ip" 2>&1)
  echo "$result"
done
```

选 `%{time_connect}` 最小的 IP（通常 20.205.243.x 和 185.199.108.x 系列延迟最低）。

### 4. 写入 hosts 文件

创建 VBScript 通过 UAC 提权写入 hosts：

```vbscript
Set UAC = CreateObject("Shell.Application")
cmd = "Add-Content -Path 'C:\Windows\System32\drivers\etc\hosts' -Value ([Environment]::NewLine + '# GitHub加速 by Claude' + [Environment]::NewLine + '<IP1> github.com' + [Environment]::NewLine + '<IP2> api.github.com' + [Environment]::NewLine + '<IP3> codeload.github.com' + [Environment]::NewLine + '<IP4> raw.githubusercontent.com' + [Environment]::NewLine + '<IP5> raw.githubusercontent.com')"
UAC.ShellExecute "powershell", "-Command " & cmd, "", "runas", 1
```

执行 VBS：`cscript //nologo 脚本路径`

需要同时移除旧的 hosts 条目避免冲突：
```vbscript
Set UAC = CreateObject("Shell.Application")
cmd = "$p = 'C:\Windows\System32\drivers\etc\hosts'; $c = (Get-Content $p) | Where-Object {$_ -notmatch '140\.82\.114\.4|20\.205\.243'}; [System.IO.File]::WriteAllText($p, ($c -join [Environment]::NewLine) + [Environment]::NewLine, [System.Text.Encoding]::ASCII)"
UAC.ShellExecute "powershell", "-Command " & cmd, "", "runas", 1
```

### 5. 验证

```bash
# 验证 DNS 解析已使用新 IP
powershell -Command "Resolve-DnsName github.com"

# 验证连接速度
curl -s -o /dev/null -w "HTTP %{http_code} %{time_total}s (connect: %{time_connect}s)\n" --connect-timeout 10 https://github.com

# 验证 raw 文件下载（关键用例）
curl -s -o /dev/null -w "HTTP %{http_code} %{time_total}s (connect: %{time_connect}s)\n" --connect-timeout 10 https://raw.githubusercontent.com/expressjs/express/master/package.json
```

### 6. 清理临时文件

删除临时创建的 .vbs 和 .ps1 文件。

## 常用 IP 参考（上次实测值）

| 域名 | 推荐 IP | 连接延迟 |
|---|---|---|
| github.com | 20.205.243.166 | ~73ms |
| api.github.com | 20.205.243.168 | ~1093ms |
| codeload.github.com | 20.205.243.165 | ~75ms |
| raw.githubusercontent.com | 185.199.108.133 | ~73ms |

注意：IP 会随时间变化，每次执行前应重新测试。

## 清理条目

如需移除加速配置，从 hosts 文件中删除 `# GitHub` 到 `raw.githubusercontent.com` 之间的所有行即可。
