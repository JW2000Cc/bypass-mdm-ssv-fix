# bypass-mdm-ssv-fix

Hardened SSV-path fix for [assafdori/bypass-mdm](https://github.com/assafdori/bypass-mdm) —— macOS Tahoe 26 可用，13 个屏蔽域名，hosts 文件加锁。

---

## 🚀 命令 1：解除 MDM（在 macOS Recovery Terminal 里跑）

**场景**：抹机后重启卡在 "Remote Management / 此 Mac 由 XX 管理" 蓝屏。开机长按电源进 Recovery → Utilities → Terminal，粘贴下面这一行回车：

```bash
curl -fL https://raw.githubusercontent.com/JW2000Cc/bypass-mdm-ssv-fix/main/bypass-mdm-v2.sh -o /tmp/b.sh && chmod +x /tmp/b.sh && /tmp/b.sh
```

跑完看到绿框 `MDM Bypass Completed Successfully!` → `reboot` → 不再有蓝屏，进登录窗口。

---

## 🔓 命令 2：解锁 hosts 文件（日后想恢复编辑权时跑）

**场景**：进系统后想自己改 `/etc/hosts`（比如 Docker、自定义 DNS、解禁某个被屏蔽的域名）。**默认 hosts 被 `chflags uchg` 锁住了，必须先解锁才能编辑**。在普通 Terminal 里跑：

```bash
sudo chflags nouchg /etc/hosts
```

输 Mac 密码回车，之后 `/etc/hosts` 就能正常编辑了。改完想再锁回来：

```bash
sudo chflags uchg /etc/hosts
```

---

## 跟上游 (assafdori/bypass-mdm) 的差异

### 1. SSV 路径修复（核心 bug 修复）

上游把 `hosts` 和 `ConfigurationProfiles` 写到只读的 Signed System Volume，macOS Big Sur+ 必挂、Tahoe 26 致命。重定向到 data volume 的 firmlink 源路径。

### 2. 扩展屏蔽域名 3 → 13

| 类别 | 域名 |
|---|---|
| **MDM/DEP 核心** | `deviceenrollment.apple.com` · `mdmenrollment.apple.com` · `iprofiles.apple.com` |
| **ABM/ASM 企业管理** | `acmdm.apple.com` · `axm-adm-enroll.apple.com` · `axm-adm-mdm.apple.com` · `axm-app.apple.com` · `vpp.itunes.apple.com` · `ws-ee-maidsvc.icloud.com` |
| **遥测/分析** | `iadsdk.apple.com` · `metrics.apple.com` · `metrics.icloud.com` · `radarsubmissions.apple.com` |

**故意没屏蔽**（屏蔽了会废）：`albert.apple.com`（激活）· `gdmf` / `mesu`（系统更新）· `gs.apple.com`（App Store）· `identity.apple.com`（Apple ID 登录）。

### 3. hosts 文件加锁（`chflags uchg`）

防止 macOS 升级或 "Erase All Content and Settings" 把 hosts 重置回原状导致 MDM 域名解封。日后解锁见**命令 2**。

### 4. 增加 2 个 Setup Assistant 跳过标记

`.cloudConfigSetupHidden` + `.cloudConfigSetupSkip` —— 双保险，防止 Setup Assistant 弹任何 iCloud / Apple ID 引导。

---

## 完整改动 diff

```diff
- hosts_file="$system_path/etc/hosts"
+ hosts_file="$data_path/private/etc/hosts"

- config_path="$system_path/var/db/ConfigurationProfiles/Settings"
+ config_path="$data_path/private/var/db/ConfigurationProfiles/Settings"

# 域名数组 + chflags 锁定 (新增 ~25 行)
# Setup 跳过标记 (新增 2 行)
```

MIT license 保留上游归属。
