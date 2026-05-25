# bypass-mdm-ssv-fix

## 🚀 一键运行（在 macOS Recovery Terminal 里）

```bash
curl -fL https://raw.githubusercontent.com/JW2000Cc/bypass-mdm-ssv-fix/main/bypass-mdm-v2.sh -o /tmp/b.sh && chmod +x /tmp/b.sh && /tmp/b.sh
```

---

## What this is

Personal SSV-path fix for [assafdori/bypass-mdm](https://github.com/assafdori/bypass-mdm). The upstream script writes hosts/config to the read-only Signed System Volume, which fails on macOS Big Sur+ and is fatal on macOS Tahoe 26. This fork redirects those two writes to the data volume's firmlinked path.

## What changed

Two lines only:

```diff
- hosts_file="$system_path/etc/hosts"
+ hosts_file="$data_path/private/etc/hosts"

- config_path="$system_path/var/db/ConfigurationProfiles/Settings"
+ config_path="$data_path/private/var/db/ConfigurationProfiles/Settings"
```

Credit to original author. MIT license preserved.
