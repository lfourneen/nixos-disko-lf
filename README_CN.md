# NixOS-Disko-LF

[English](./README.md) | 简体中文

这是一个使用 **Disko 声明式分区** 安装 `NixOS` 的教程，文件系统采用 `BTRFS`。在 NixOS Live ISO 中直接编写并执行 `disko.nix`，一次性完成 GPT 分区、LUKS2 双加密（主分区 + swap）、BTRFS 子卷创建以及高性能挂载选项。

本项目有以下特征/优点：
- 加入 **BTRFS 根目录回滚服务**（`rollback`），确保 impermanence 真正实现“每次重启后根目录纯净”。
- 保留单一密码的简化方案（推荐继续使用相同 LUKS 密码，后续再配 TPM2 自动解锁即可完全免输密码）。
- BTRFS 挂载参数优化。
- 安装流程完全声明式，安装成功后可直接使用 disko 维护磁盘配置。

**警告**：以下操作会**完全擦除**目标 SSD，请提前备份所有数据。假设磁盘为 `/dev/nvme1n1`（请先运行 `lsblk` 确认设备名）。

## 纯净安装

### 1. 准备环境（在 NixOS Live ISO 终端）

```bash
# 安装必要工具
nix-env --option substituters "https://mirrors.ustc.edu.cn/nix-channels/store https://cache.nixos.org/" -iA nixos.git nixos.neovim nixos.mkpasswd

# 确认磁盘
lsblk
```

### 2. 使用 Disko 声明式配置文件

```bash
cd /etc/nixos
sudo git clone https://github.com/lfourneen/nixos-disko-lf.git
```

然后，执行以下命令让 Disko **自动完成分区、LUKS2 加密、BTRFS 创建及挂载**（整个过程会提示输入两次 LUKS 密码）：

**警告：** 请根据自己的需求来修改 `disko.nix`。

```bash
sudo nix --option substituters "https://mirrors.ustc.edu.cn/nix-channels/store https://cache.nixos.org/" --extra-experimental-features "nix-command flakes" run github:nix-community/disko -- --mode disko /etc/nixos/nixos-disko-lf/disko.nix
```

执行完成后，所有分区、加密容器和子卷已自动挂载到 `/mnt`。

### 3. 生成配置并编辑

```bash
sudo nixos-generate-config --root /mnt

# 覆盖自动生成的 configuration.nix
sudo cp -r /etc/nixos/nixos-disko-lf/configuration.nix /mnt/etc/nixos/  # 注意个性化修改configuration.nix
```

**注意：** 不要 `imports` 自动生成的 `hardware-configuration.nix`，其与 `disko.nix` 冲突。

**预设用户密码**

由于系统开启了根目录回滚，为了防止重启后账户密码丢失，我们需要在安装前将密码哈希持久化到 /persist 目录。

```bash
# 创建存放密码的持久化目录
sudo mkdir -p /mnt/persist/passwords

# 生成你的用户密码哈希（替换 lfour 为你的用户名）
# 输入命令后会提示你输入并确认密码
mkpasswd -m sha-512 | sudo tee /mnt/persist/passwords/lfour

# 生成 root 用户密码哈希
mkpasswd -m sha-512 | sudo tee /mnt/persist/passwords/root

# 设置严格权限，确保安全
# 先为文件设置 600 权限，再为目录设置 700 权限
sudo chmod 600 /mnt/persist/passwords/*
sudo chmod 700 /mnt/persist/passwords
```

### 4. 完成安装

```bash
sudo nixos-install --option substituters "https://mirrors.ustc.edu.cn/nix-channels/store https://cache.nixos.org/" --root /mnt
sudo reboot
```

重启后，如果两个容器使用相同的 LUKS 密码，引导时只需输入**一次**；systemd 会缓存并用于另一个容器，第一个提示可能来自任意一个容器。如果选择了不同的密码，则需要分别输入。impermanence + rollback 服务将确保每次重启后 `/` 目录保持纯净状态。

### 5. TPM2 自动解锁

安装完成系统后，替换已有的 TPM2 slot 并绑定两个容器：

```bash
# 绑定根分区（LUKS 容器 enc）
sudo systemd-cryptenroll --wipe-slot=tpm2 --tpm2-device=auto /dev/disk/by-partlabel/disk-main-nixos

# 绑定交换分区（LUKS 容器 enc-swap）
sudo systemd-cryptenroll --wipe-slot=tpm2 --tpm2-device=auto /dev/disk/by-partlabel/disk-main-swap
```

分别输入容器原有的 LUKS 密码，然后重启，之后不再提示输入密码。

这种绑定不校验 PCR，因此固件、BIOS、内核和 initrd 更新都不会让自动解锁失效。TPM 仍把卷绑定到这台机器，但任何在这台机器上启动的系统都可以解封。Secure Boot 关闭时这是合理的取舍；如果要启用 Secure Boot 并校验启动链，改用 `--tpm2-pcrs=7`，并在 Secure Boot 策略或固件变化后重新绑定。

不要绑定 PCR 0 或 1：它们记录固件代码和配置，固件或 BIOS 更新后会变化。

