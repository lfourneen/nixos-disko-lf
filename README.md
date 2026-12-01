# NixOS-Disko-LF

English | [简体中文](./README_CN.md)

This is a tutorial for installing `NixOS` with **declarative partitioning using Disko**, using the `BTRFS` filesystem. Directly write and execute a `disko.nix` on a NixOS Live ISO to complete GPT partitioning, LUKS2 dual encryption (main partition + swap), BTRFS subvolume creation, and high-performance mount options in one step.

This project has the following features/advantages:

- Add a **BTRFS root rollback service** (`rollback`), ensuring that impermanence truly achieves a “pristine root directory after every reboot”.
- Keep the simplified single password scheme (recommend continuing with the same LUKS password; later, configure TPM2 auto-unlock to completely eliminate password entry).
- Optimize BTRFS mount parameters.
- Fully declarative installation flow; after successful installation, you can use Disko directly to maintain the disk configuration.

**Warning**: The following operation will **completely erase** the target SSD. Back up all data beforehand. The disk is assumed to be `/dev/nvme1n1` (run `lsblk -f` first to confirm the device name).

## Clean Installation

### 1. Prepare the Environment (in the NixOS Live ISO terminal)

```bash
# Install necessary tools
nix-env -iA nixos.git nixos.neovim nixos.mkpasswd

# Confirm the disk
lsblk
```

### 2. Use the Disko Declarative Configuration

```bash
cd /etc/nixos
sudo git clone https://github.com/lfourneen/nixos-disko-lf.git
```

Then run the following command to let Disko **automatically complete partitioning, LUKS2 encryption, BTRFS creation, and mounting** (you will be prompted to enter the LUKS password twice during the process):

**Warning:** Modify `disko.nix` according to your own needs.

```bash
sudo nix --extra-experimental-features "nix-command flakes" run github:nix-community/disko -- --mode disko /etc/nixos/nixos-disko-lf/disko.nix
```

When execution finishes, all partitions, encrypted containers, and subvolumes are automatically mounted at `/mnt`.

### 3. Generate and Edit Configuration

```bash
sudo nixos-generate-config --root /mnt

# Overwrite the automatically generated configuration.nix
sudo cp -r /etc/nixos/nixos-disko-lf/configuration.nix /mnt/etc/nixos/  # Remember to personalize configuration.nix
```

**Note:** Do not `imports` the automatically generated `hardware-configuration.nix`; it conflicts with `disko.nix`.

**Preset User Passwords**

Since the system enables root rollback, we need to persist password hashes to the `/persist` directory before installation to prevent losing account passwords after a reboot.

```bash
# Create the persistent directory for passwords
sudo mkdir -p /mnt/persist/passwords

# Generate the password hash for your user (replace lfour with your username)
# After executing the command, you will be prompted to enter and confirm the password
mkpasswd -m sha-512 | sudo tee /mnt/persist/passwords/lfour

# Generate the password hash for the root user
mkpasswd -m sha-512 | sudo tee /mnt/persist/passwords/root

# Set strict permissions to ensure security
# First set 600 permissions for files, then set 700 permissions for the directory
sudo chmod 600 /mnt/persist/passwords/*
sudo chmod 700 /mnt/persist/passwords
```

### 4. Complete the Installation

```bash
sudo nixos-install --root /mnt
sudo reboot
```

After rebooting, if both containers use the same LUKS password, you only need to enter it **once** during boot; systemd caches the passphrase for the other container. The first prompt may come from either container. If you chose different passwords, each container prompts separately. The impermanence + rollback service ensures that the `/` directory remains pristine after every restart.

### 5. TPM2 Auto-Unlock

After the system installation is complete, replace any existing TPM2 slot and bind both containers:

```bash
# Bind the root partition (LUKS container enc)
sudo systemd-cryptenroll --wipe-slot=tpm2 --tpm2-device=auto /dev/disk/by-partlabel/disk-main-nixos

# Bind the swap partition (LUKS container enc-swap)
sudo systemd-cryptenroll --wipe-slot=tpm2 --tpm2-device=auto /dev/disk/by-partlabel/disk-main-swap
```

Enter the LUKS password for each container, then reboot. You should no longer be prompted for a password.

This enrollment does not bind to PCRs, so firmware, BIOS, kernel, and initrd updates do not invalidate auto-unlock. The TPM still binds the volumes to this machine, but any OS booted on the machine can unseal them. With Secure Boot disabled this is a reasonable tradeoff. If you enable Secure Boot and want boot-chain binding, use `--tpm2-pcrs=7` instead and re-enroll after changing the Secure Boot policy or firmware.

Do not bind to PCR 0 or 1: they measure firmware code and configuration and change on firmware or BIOS updates.

