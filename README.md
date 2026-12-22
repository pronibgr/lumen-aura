<p align="center">
  <img src="Assets/aura.png" alt="lumen aura logo" width="128">
</p>

<h1 align="center">lumen aura</h1>

<p align="center">a cross-platform vpn client for modern tunnels, anti-censorship protocols and flexible routing.</p>

<p align="center">
  <a href="https://github.com/pronibgr/lumen-aura/releases/latest">download</a> ·
  <a href="https://github.com/pronibgr/lumen-aura/issues">issues</a> ·
  <a href="LICENSE">license</a>
</p>

---

## ✨ features

- one clean interface for desktop and android
- split tunneling and application routing
- subscriptions, server groups and manual node configuration
- logs, connection diagnostics and system proxy integration
- support for modern anti-censorship and classic vpn protocols

## 🛡️ supported protocols

### modern and anti-censorship

**vless** (reality, vision), **amneziawg**, **hysteria 2**, **tuic v5**, **shadowsocks 2022**, **shadowtls**, **naiveproxy**, **vmess** and **trojan**.

### classic vpn

**wireguard**, **openvpn**, **ikev2 / ipsec**, **sstp** and **softether**.

## 📦 downloads

get the latest release from the [releases page](https://github.com/pronibgr/lumen-aura/releases/latest).

| platform | package | notes |
| --- | --- | --- |
| windows | `lumen-aura-win-x64.zip` | portable self-contained build |
| linux | `lumen-aura-linux-x64.tar.gz` | portable self-contained build |
| android | `lumen-aura-android.apk` | arm64-v8a and x86_64 |

## 🚀 quick start

### windows

download and unpack the windows archive, then run `aura.exe`.

### linux

download and unpack the linux archive, then run:

```bash
chmod +x aura
./aura
```

for arch-based distributions, an aur package is also included in the repository under `aur/`.

### android

download the apk, install it on android 8.0 or newer, and allow the vpn connection when prompted.

## 🧰 build from source

requires **.net 10 sdk**.

```bash
dotnet restore
dotnet build -c release
```

desktop publish examples:

```bash
dotnet publish aura.csproj -c release -r win-x64 --self-contained true
dotnet publish aura.csproj -c release -r linux-x64 --self-contained true
```

android:

```bash
dotnet publish Android/aura.Android.csproj -c release -f net10.0-android
```

## 📄 license

see [license](LICENSE).
