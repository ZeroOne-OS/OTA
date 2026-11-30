# ZeroOne OS OTA

What ZeroOne OS phones read from this branch (`zero-17`, one branch per Android version):

| File | Read by | URL |
|---|---|---|
| `<device>.json` | Updater (`updater_server_url`) | `https://raw.githubusercontent.com/ZeroOne-OS/OTA/zero-17/{device}.json` |
| `changelog/<device>.md` | ZeroOne Hub, Changelog | `https://raw.githubusercontent.com/ZeroOne-OS/OTA/zero-17/changelog/{device}.md` |
| `info/device-info.json` | Updater (`device_info_url`) | `https://raw.githubusercontent.com/ZeroOne-OS/OTA/zero-17/info/device-info.json` |

`{device}` is `ro.zeroone.device` (`onyx`).

## `<device>.json`

The Updater's format. ZeroOne OS is a rolling release of version 17: builds are told apart by
their date.

```json
{
  "response": [
    {
      "datetime": 1795398393,
      "filename": "ZeroOne-v17-20261130-onyx-UNOFFICIAL.zip",
      "id": "<sha256 of the zip>",
      "romtype": "UNOFFICIAL",
      "size": 4402341888,
      "url": "https://.../ZeroOne-v17-20261130-onyx-UNOFFICIAL.zip",
      "version": "17"
    }
  ]
}
```

## `changelog/<device>.md`

Newest build first. Each build is a `## YYYY-MM-DD` heading followed by `- ` lines; a `### ` line
groups them. ZeroOne Hub shows it as written.
