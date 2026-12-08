# KOK SSH Manager

VPS ပေါ်မှာ SSH အကောင့်တွေ စီမံတဲ့ menu script — KØ.K ကိုယ်ပိုင် အသစ်ရေးထားတဲ့ code ဖြစ်ပါတယ်။

## တပ်ဆင်နည်း (VPS ပေါ်မှာ)

ဒီ folder တစ်ခုလုံးကို VPS ပေါ် တင်ပြီး:

```bash
sudo bash install.sh
```

တပ်နေစဉ် Serial Key တောင်းရင် `keys.txt` ထဲက key တစ်ခုကို ထည့်ပါ။

GitHub ကနေ one-line တပ်ချင်ရင် `install.sh` ထဲက `RAW_BASE` က
`KOKOWNER/kok-manager` အတိုင်း အဆင်သင့် ဖြစ်နေပါပြီ။

⚠️ **သတိပြု:** `keys.txt` ကို GitHub မှာ ဘယ်တော့မှ မတင်ပါနဲ့ —
serial key တွေ public ဖြစ်သွားမယ်။ `gh_publish.py` က `keys.txt` ကို
တင်တာ မဟုတ်ဘူး (upload list မှာ မပါဘူး)၊ ဒါပေမဲ့ folder တစ်ခုလုံး
manual တင်ရင် `keys.txt` ပါ ပါသွားနိုင်လို့ အရင် ဖယ်ထားပါ။

## သုံးနည်း

```bash
menu
```

- Menu ကို အပိုင်း ၄ ခု (USER MANAGEMENT / VPN & PROTOCOLS / SYSTEM SETTINGS / DANGER ZONE) နဲ့ နှစ်ကော်လံ ပြတယ်
- SSH အကောင့် ထုတ် (username + password (Enter = auto) + days + connection limit + **bandwidth limit GB**, ပြီးရင် client config တန်း ထုတ်ပေး) / သက်တမ်းတိုး / ဖျက် / Lock / Unlock / Edit (password, ရက်, limit, bandwidth ပြင်) / စာရင်း (Bandwidth used ကော်လံ ပါ) / Generate Client Config
- Online user ကြည့်၊ session ပိတ်ချ
- Protocol & Panel Management: badvpn (UDP 7300), udp-custom, SSL Tunnel (444), DNSTT (53), Websockets Proxy (version ရွေး), Nginx Proxy (80/443), ZiVPN (UDP 5667), X-UI Panel — install/uninstall + status
- Traffic Monitor (Lite) + Speedtest
- Block Torrent (Anti-P2P), SSH Banner, Auto-Reboot Task, Cleanup Expired, Backup/Restore, Uninstall [99]
- သက်တမ်းကုန် အကောင့်တွေ နာရီတိုင်း အလိုအလျောက် ဖျက်ပေးတယ်
- Multi-login limit ကို မိနစ်တိုင်း စစ်ပြီး ပိုနေတဲ့ connection တွေ ပိတ်ပေးတယ်
- **Bandwidth (GB) limit**: အကောင့် တစ်ခုချင်း traffic ကို iptables owner-match counter နဲ့ တိုင်းတယ် — quota ပြည့်ရင် အကောင့် lock + session ပိတ် (`BW-LOCK`), Edit မှာ quota တိုးပေး/0 လုပ်ရင် ၁ မိနစ်အတွင်း auto unlock (`BW-UNLOCK`)။ သုံးပြီးသား ပမာဏ `/etc/kok-manager/bw.state` မှာ သိမ်းလို့ reboot ကြောင့် မပျက်ဘူး

## DNSTT (SlowDNS)

Protocol Manager ထဲက `[7] Install/View DNSTT (Port 53)`:

- **Setup** – မူရင်း script ရဲ့ flow အတိုင်း:
  1. Port 53 ကို လွှတ်ပေး (systemd-resolved ကို ရပ်)၊ port လွတ်/မလွတ် စစ်
  2. Forward ရွေး: `[1]` SSH (local SSH port) / `[2]` V2Ray backend (port 8787)
  3. DNS records: `auto` (parent domain ထည့်ရုံနဲ့ nameserver + tunnel domain auto ထုတ်) / `custom` (nameserver domain + tunnel domain ကိုယ်တိုင် ထည့်)
  4. MTU ထည့် (သို့) Enter = default
  5. Key အသစ် auto ထုတ် (`server.key` / `server.pub`)၊ `dnstt` systemd service အနေနဲ့ UDP **53 တိုက်ရိုက်** run
- Setup ပြီးရင် **DNSTT Connection Details** ပြပေးတယ် (Tunnel Domain / Public Key / Forwarding To / NS Record) — customer တွေကို ဒါပဲ ပေးရုံပဲ
- တစ်ခါထည့်ရမယ့် **DNS record ၂ ခု** ကိုလည်း ပြပေးတယ် (Cloudflare မှာ DNS only / grey cloud):
  1. `A` record: `<nameserver domain>` → ဆာဗာ IP
  2. `NS` record: `<tunnel domain>` → `<nameserver domain>`
- **View** – Connection Details ပြန်ပြ၊ **Uninstall** – service ဖျက် + systemd-resolved ပြန်ဖွင့်
- dnstt-server binary ကို GitHub release ကနေ pre-compiled ဆွဲချ (မရှိသေးရင် source ကနေ တစ်ခါ build)

## Orphan အကောင့် ပြန်သွင်း (Re-register)

Linux မှာ အကောင့် ရှိနေပြီး managed list (`users.db`) မှာ မရှိရင် (ဥပမာ
uninstall တုန်း အကောင့် မဖျက်ခဲ့ရင်):
- Menu → **Create New User** → အဲဒီ username ရိုက်ရင် "Re-register this
  user under KOK management? (y/n)" လို့ မေးတယ် — `y` ဆို password /
  ရက် / limit / bandwidth အသစ် သတ်မှတ်ပြီး list ထဲ ပြန်သွင်းပေးတယ်။
- Renew / Edit / Lock / Unlock လုပ်တုန်း အဲဒီ username ရိုက်ရင်လည်း
  အတူတူ မေးပြီး ပြန်သွင်းပေးတယ်။
- **Restore User Data** လုပ်တုန်း backup ထဲက user က Linux မှာ ရှိနေရင်
  တစ်ယောက်ချင်း မေးပြီး backup က password/expiry နဲ့ ပြန်သွင်းပေးတယ်။
- Uninstall လုပ်တုန်း အကောင့် မဖျက်ဘူးဆို `users.db` + `keys.txt` ကို
  ချန်ထားပေးတယ် — ပြန် install ရင် အဲဒီ အကောင့်တွေ ဆက်ပြီး manage
  လုပ်လို့ရတယ်။

## Watchdog (အမြဲ run နေအောင်)

- `kok-watchdog.sh` က ၅ မိနစ်တစ်ခါ (cron) + reboot တိုင်း run တယ်။
- stunnel4 / nginx / sshd / X-UI တို့ကို `Restart=always` drop-in နဲ့
  ထားပေးတယ် (unit file ကိုယ်တိုင် မပြင်ဘူး — upstream update က
  ဖျက်လို့ မရဘူး)။ `systemctl disable <service>` လုပ်ထားရင် watchdog က
  မထိဘူး — အဲဒါက ရပ်ချင်တဲ့အခါ သုံးတဲ့ escape hatch ပါ။
- Enabled ဖြစ်ပြီး သေနေတဲ့ service ကို ပြန် run ပေးတယ်။ DNSTT သေနေပြီး
  UDP :53 ကို တခြား process (systemd-resolved) က ယူထားရင် log မှာ
  သတိပေးတယ် — restart လုပ်ရုံနဲ့ မရဘူး။
- Torrent block ဖွင့်ထားရင် reboot ပြီးလည်း rule တွေ ပြန်ထည့်ပေးတယ်
  (`/etc/kok-manager/torrent_block` file က ရည်ရွယ်ချက် မှတ်ထားတယ်)။

## Pinned upstream versions

Internet ကနေ ဆွဲတဲ့ binary/installer တိုင်း fixed version + checksum နဲ့
စစ်ပြီးမှ သုံးတယ် (`kok-menu.sh` အပေါ်ပိုင်းက constants တွေ ကြည့်):
- **X-UI:** 3x-ui `v3.12.0` — installer sha256 စစ်ပြီး run တယ်၊
  installer ကိုယ်တိုင်လည်း release tarball checksum စစ်တယ်။
- **badvpn:** tag `1.999.130` (commit `752c6b49…`) — checkout ပြီးရင်
  commit id ပြန်စစ်တယ်၊ build ပြီးတဲ့ commit ကို
  `/etc/kok-manager/badvpn.commit` မှာ မှတ်တယ်။
  `BADVPN_COMMIT_OVERRIDE=<sha>` နဲ့ တခြား commit build လို့ရတယ်။
- **udp-custom:** commit `c76058cd…` + sha256 စစ်။ amd64 ပဲ ရတယ် —
  arm64 binary upstream မှာ မရှိလို့ cleanly ငြင်းတယ်။
- **ZiVPN:** `udp-zivpn_1.4.9` + sha256 စစ် (amd64/arm64)။
- **dnstt source fallback:** Mygod/dnstt commit `17aa1fed…` — prebuilt
  binary (tools-v1 mirror) က checksum မရှိလို့ `-gen-key` smoke test နဲ့
  စစ်တယ်။
- **Go toolchain:** `1.22.12` + sha256 စစ်၊ install ပြီးရင်
  `go version` ပြန်စစ်တယ်။

## Serial Key အသစ် ထုတ်နည်း (ပိုင်ရှင်အတွက်)

```bash
kok-genkey
```

Key အသစ် ထွက်လာပြီး `/etc/kok-manager/keys.txt` မှာ အလိုအလျောက် မှတ်သွားမယ် —
အဲဒီ key ကို နောက်ဆာဗာ တစ်လုံးမှာ သုံးလို့ရတယ်။

## ဖိုင်တွေ

| ဖိုင် | အလုပ် |
|---|---|
| `install.sh` | တပ်ဆင်တဲ့ script |
| `kok-menu.sh` | အဓိက menu program (`menu` command) |
| `kok-expire.sh` | သက်တမ်းကုန် အကောင့် ရှင်းတာ (cron, နာရီတိုင်း) |
| `kok-limit.sh` | multi-login limit စစ်တာ (cron, မိနစ်တိုင်း) |
| `kok-genkey.sh` | serial key အသစ် ထုတ်တာ |
| `keys.txt` | serial key စာရင်း (စတင်သုံးဖို့ key ၃ ခု ပါတယ်) — ⚠️ GitHub မှာ ဘယ်တော့မှ မတင်ရ |
| `kok-watchdog.sh` | service တွေ အမြဲ run နေအောင် စောင့်ကြည့်တာ (cron, ၅ မိနစ်တစ်ခါ + reboot) |
| `wsproxy.go` | Websockets Proxy source (falconproxy-compatible, prebuilt မရရင် build လုပ်ဖို့) |

ဒေတာက `/etc/kok-manager/users.db` မှာ root ပဲ ဖတ်လို့ရအောင် (600) သိမ်းတယ်။
Log: `/var/log/kok-manager.log`
