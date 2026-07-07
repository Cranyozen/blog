---
title: 记一次 CachyOS(Archlinux) 新系统初始化的过程
slug: setup-cachyos
description: 配置镜像，安装软件...
date: 2026-07-06 00:00:00+0800
# math: true
---

趁着重装新系统的功夫, 配置 CachyOS, 作为记录便于以后查找

## 配置 pacman/yay/paru

- 滚系统
    ```bash
    sudo pacman -Syu
    ```

- 安装 [paru](https://github.com/morganamilo/paru)
    ```bash
    sudo pacman -S --needed base-devel
    git clone https://aur.archlinux.org/paru.git
    cd paru
    makepkg -si
    cd ..
    rm -rf paru
    ```

- 配置 [archlinuxcn 源](https://www.archlinuxcn.org/archlinux-cn-repo-and-mirror/) [mirrorlist](https://github.com/archlinuxcn/mirrorlist-repo)
    ```bash
    sudo pacman -Sy archlinuxcn-keyring
    sudo nano /etc/pacman.conf
    ```
    添加：
    ```
    [archlinuxcn]
    Server = https://repo.archlinuxcn.org/$arch
    ```
    或者 [CERNET 源](https://help.mirrors.cernet.edu.cn/archlinuxcn/)：
    ```
    [archlinuxcn]
    Server = https://mirrors.cernet.edu.cn/archlinuxcn/$arch
    ```


## fcitx5

```bash
sudo pacman -S fcitx5-im fcitx5-chinese-addons fcitx5-configtool
```
根据 [fcitx5 ArchLinux Wiki](https://wiki.archlinuxcn.org/wiki/Fcitx_5#KDE_Wayland) 配置 KDE Wayland 环境变量

为了支持运行于 Xwayland 的 GTK 软件，在`~/.config/gtk-3.0/settings.ini`中添加：
```ini
[Settings]
gtk-im-module = fcitx
```
为了支持 Qt5 和运行于 Xwayland 的 Qt 软件，设置以下环境变量:
```bash
nano /etc/environment
```
添加
```env
QT_IM_MODULES=wayland;fcitx
QT_IM_MODULE=fcitx
XMODIFIERS=@im=fcitx
```
- 最好的配置：
    - 设置 `XMODIFIERS=@im=fcitx` 以便 XWayland 应用程序使用 fcitx5
        - 编辑 
    - 通过 "系统设置" -> "虚拟键盘" -> 选择 Fcitx 5 来启动 fcitx5
    - **不要设置 `GTK_IM_MODULE` & `QT_IM_MODULE` & `SDL_IM_MODULE`**。你可以通过运行 im-config 并选择 "不设置任何 IM" 来取消设置 GTK_IM_MODULE & QT_IM_MODULE，并使用桌面默认值。
    - 运行 chromium/electron 应用程序时使用以下参数：
      ```
      --enable-features=UseOzonePlatform --ozone-platform=wayland --enable-wayland-ime
      ```


## 配置 GitHub SSH GPG Key

先设置 git 用户信息：
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```
生成 SSH Key：
```bash
ssh-keygen -t ed25519 -C "your.email@example.com"
```
将生成的公钥添加到 GitHub：
```bash
cat ~/.ssh/id_ed25519.pub
```
生成 GPG Key：
```bash
gpg --full-generate-key
```
将生成的 GPG Key 添加到 GitHub：
```bash
gpg --list-secret-keys --keyid-format LONG
```


## 配置字体

Todo...

## 配置 Podman

Todo...

## 配置 Python

Todo...

## 配置 Node.js

Todo...
