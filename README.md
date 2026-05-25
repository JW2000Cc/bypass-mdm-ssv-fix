# bypass-mdm-ssv-fix

Personal SSV-path fix for [assafdori/bypass-mdm](https://github.com/assafdori/bypass-mdm) — original script writes hosts/config to read-only Signed System Volume on macOS 26 (Tahoe), which fails. This fork redirects those writes to the data volume's firmlinked path.

## What changed

Two lines only:

```diff
- hosts_file="$system_path/etc/hosts"
+ hosts_file="$data_path/private/etc/hosts"

- config_path="$system_path/var/db/ConfigurationProfiles/Settings"
+ config_path="$data_path/private/var/db/ConfigurationProfiles/Settings"
```

## Usage (in macOS Recovery Terminal)

```
curl -fL https://raw.githubusercontent.com/JW2000Cc/bypass-mdm-ssv-fix/main/bypass-mdm-v2.sh -o /tmp/b.sh && chmod +x /tmp/b.sh && /tmp/b.sh
```

Credit to original author. MIT license preserved.
