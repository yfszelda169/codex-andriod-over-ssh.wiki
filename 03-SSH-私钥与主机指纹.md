# 03 SSH 私钥与主机指纹

## 密码还是私钥

第一次使用可以先选密码，确认流程通畅后再换私钥。长期使用建议使用专用私钥。

不要复用你最重要的个人私钥。给 Codex 手机连接生成一把独立密钥。

## 生成专用密钥

在可信的电脑上执行：

```bash
ssh-keygen -t ed25519 -a 100 -C "codex-remote-phone"
```

默认会生成：

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

把公钥加入 Codex SSH 主机：

```bash
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

先在本机测试：

```bash
ssh -i ~/.ssh/id_ed25519 <user>@<host>
```

## 在 App 中使用密钥文件

1. 把**私钥文件**以安全方式放到手机可访问的位置。
2. 打开 App 的连接编辑页。
3. 认证方式选择“私钥”。
4. 点击“从密钥文件读取”。
5. 选择私钥文件；如有口令，填写口令。

App 会把私钥用 Android Keystore 加密保存在本机。不要把私钥发到聊天、Issue、Wiki 或代码仓库。

如果只是临时使用，也可以使用密码登录；密码同样由 Android Keystore 加密保存。

## 核对主机指纹

第一次连接时 App 会显示 SHA-256 指纹。先在可信任的电脑上查看主机公钥：

```bash
ls /etc/ssh/*.pub
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

macOS 和 Linux 的主机公钥路径可能不同，选择实际存在的那个。把 `ssh-keygen` 输出的 SHA-256 指纹与 App 显示的指纹逐字核对。

也可以通过 SSH 读取：

```bash
ssh-keyscan -t ed25519 <host>
ssh-keygen -lf -
```

如果指纹不一致：

1. 先确认是否重装过主机或更换过 SSH 主机密钥。
2. 通过物理终端、已有可信 SSH 连接或其他可信渠道核对。
3. 不要在未核实前清除 App 中保存的指纹。

主机指纹变化不等于“点一下忽略”。它可能意味着中间人攻击，也可能只是主机重装。
