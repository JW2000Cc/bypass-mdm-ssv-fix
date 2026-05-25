# bypass-mdm-ssv-fix

Hardened SSV-path fix for [assafdori/bypass-mdm](https://github.com/assafdori/bypass-mdm).

## 🚀 一键运行（在 macOS Recovery Terminal 里）

```bash
curl -fL https://raw.githubusercontent.com/JW2000Cc/bypass-mdm-ssv-fix/main/bypass-mdm-v2.sh -o /tmp/b.sh && chmod +x /tmp/b.sh && /tmp/b.sh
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

**没**屏蔽的（会破坏正常功能，故意保留）：
- `albert.apple.com` — 首次激活必须，禁了 Mac 完全无法激活
- `gdmf.apple.com` / `mesu.apple.com` — 软件更新
- `gs.apple.com` — App Store
- `identity.apple.com` — Apple ID 登录

### 3. hosts 文件加锁（`chflags uchg`）

防止 macOS 升级或 "Erase All Content and Settings" 把 hosts 重置回原状导致 MDM 域名解封。

**日后想恢复编辑权（进系统后）：**
```bash
sudo chflags nouchg /etc/hosts
```

### 4. 增加 2 个 Setup Assistant 跳过标记

`.cloudConfigSetupHidden` + `.cloudConfigSetupSkip` —— 双保险，防止 Setup Assistant 弹任何 iCloud / Apple ID 引导。

---

## 完整改动 diff

```diff
- hosts_file="$system_path/etc/hosts"
+ hosts_file="$data_path/private/etc/hosts"

- config_path="$system_path/var/db/ConfigurationProfiles/Settings"
+ config_path="$data_path/private/var/db/ConfigurationProfiles/Settings"

# 域名数组 + 锁定 (新增 ~25 行)
# Setup 跳过标记 (新增 2 行)
```

MIT license 保留上游归属。
