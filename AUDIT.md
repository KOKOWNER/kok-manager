# KOK SSH Manager — Audit Report (code only, no live test)

- Date: 2026-12-08
- Audited: `~/workspace/kok-manager/` — `kok-menu.sh` (1,746 lines, read end to end),
  `install.sh`, `kok-expire.sh`, `kok-limit.sh`, `kok-genkey.sh`, `wsproxy.go`,
  `gh_publish.py`, `gh_update.py`, `README.md`
- Compared against (only): the teacher's public `install.sh` + v1.0.5 release note
  (binary installer, Serial Key on first run, SSH user management, v1.0.5 orphan
  re-register). The teacher's manager is a **compiled binary — its full menu is
  NOT visible**, so this audit can only compare what is publicly known.
- ဒီ report က code စစ်ချက်ပဲ — VPS မှာ live run စစ်တာ မဟုတ်ဘူး။

## အကျဉ်းချုပ်

- ဆရာ သိထားတဲ့ လုပ်ဆောင်ချက် အများစု ကိုယ့် script မှာ ရှိနေပြီ။ အဓိက လိုနေတာ
  တစ်ခုပဲ: **orphan Linux account ပြန် register** (v1.0.5)။
- ကိုယ့် mirror (tools-v1) ရှိတဲ့ အပိုင်း (dnstt, falconproxy) က လုံခြုံပြီ။
  badvpn / udp-custom / zivpn / X-UI ကတော့ သူများ server ကို မှီခိုနေတုန်း။
- ကိုယ်ရေး systemd unit ၆ ခုက `Restart=always` ပါတယ်။ stunnel / nginx / sshd /
  X-UI ကတော့ မပါတယ်။ watchdog script လည်း မရှိဘူး။
- Bug အကြီးတစ်ခု တွေ့တယ်: `dnstt_choose_key` ကို ခေါ်ထားပြီး define မလုပ်ထားဘူး
  (DT Proxy standalone setup ပျက်မယ်)။

---

## 1. ဆရာ သိထားတဲ့ အပြုအမူ — ကိုယ့်ဘက်က လိုနေတာ / အားနည်းတာ

### G1 — Orphan Linux account ပြန် register မရဘူး (v1.0.5 feature, MISSING)

- ဆရာ v1.0.5: Linux မှာ account ရှိနေပြီး managed list မှာ မရှိရင်
  "Re-register this user? (y/n)" မေးပြီး password/expiry/limit/bandwidth ပြန်
  သတ်မှတ်ပြီး list ထဲ ပြန်သွင်းပေးတယ်။
- ကိုယ့် script `kok-menu.sh:239` (`create_account`):
  `if id "$u" >/dev/null 2>&1; then echo "User '$u' already exists."; return; fi`
  — ငြင်းပစ်ရုံပဲ, ပြန်သွင်းဖို့ မေးတာ မရှိဘူး။
- အဲ့ဒီ gap က တခြား နေရာ ၂ ခုမှာပါ ထပ်တယ်:
  - `restore_accounts` (`kok-menu.sh:~1661`): backup ထဲက user က Linux မှာ
    ရှိနေရင် `skipped++` လုပ်ပြီး ကျော်သွားတယ် — ပြန်သွင်းတာ မလုပ်ဘူး။
  - `pick_user` (`kok-menu.sh:287-298`): managed list (`users.db`) ထဲက user
    ပဲ ရွေးလို့ရတယ် — orphan account ကို renew / edit / lock / unlock
    လုပ်လို့ကို မရဘူး။
- ဆက်စပ်ချက်: ကိုယ့် `uninstall()` က "account တွေ ဖျက်မလား?" လို့ မေးပြီး
  "no" ဆိုရင် Linux account တွေ ချန်ထားပြီး `users.db` ကို ဖျက်ပစ်တယ်
  (`rm -rf $CONF_DIR`) — အဲ့ဒါက orphan အတိအကျ ဖြစ်သွားပြီး, ပြန် register
  လမ်း မရှိတော့ အဲ့ဒီ account တွေ ပြန်သုံးလို့ မရတော့ဘူး။

### G2 — Uninstall အပြုအမူ ဆရာနဲ့ မတူဘူး

- ဆရာ v1.0.5 note အရ: uninstall က managed list ပဲ ဖျက်ပြီး Linux account
  တွေ ချန်ထားတယ် (အဲ့ဒါကြောင့် orphan ပေါ်တာ)။
- ကိုယ့် `uninstall()` (`kok-menu.sh:~1678`): account ဖျက်မလား အရင် မေးတယ်။
  "yes" ဆို account တွေ ဖျက်တယ် (ဆရာနဲ့ မတူ), "no" ဆို ချန်ထားတယ်
  (ဆရာနဲ့ တူ) — ဒါပေမဲ့ နှစ်မျိုးလုံး `keys.txt` + `users.db` ကို ဖျက်ပစ်တယ်။
  ပြန် install ရင် serial key အသစ် လိုမယ် (install.sh က server ပေါ်မှာ အသစ်
  ထုတ်ပေးတယ်, `install.sh:60-72`)။

### G3 — Serial Key: ရှိနေတယ်, ဒါပေမဲ့ ဆရာဘက် အတိအကျ မသိရဘူး

- ကိုယ့်ဘက်: first run မှာ Serial Key တောင်းတယ် (`check_activation`,
  `kok-menu.sh:44-68`), key ကို `keys.txt` ထဲက list နဲ့ စစ်တယ်,
  activation ကို sha256 hash အဖြစ် `.activated` မှာ သိမ်းတယ် — **local
  စစ်ဆေးမှု သက်သက်, network မခေါ်ဘူး**။ ဆရာ ပိတ်လို့ မရတဲ့ ပုံစံပဲ။
- ဆရာဘက်: key validation က local လား remote လား မသိရဘူး (binary ထဲ
  မမြင်ရလို့) — remote ဖြစ်နေရင် key revoke လုပ်ပြီး ပိတ်လို့ရမယ်။
  ဒါက binary စစ်မှ (strings / network observe) ပဲ သိရမယ်။

### ရှိနေပြီ (ဆရာနဲ့ ယှဉ်ရင် လိုတာ မဟုတ်) — G4

- Create / renew / delete / lock / unlock / list / edit / client config,
  expiry, connection limit, bandwidth limit — အားလုံး ရှိနေတယ်
  (`kok-menu.sh:236-483`)။
- Cloudflare DNS automation, traffic monitor + speedtest, anti-torrent,
  SSH banner, auto-reboot, backup/restore — ကိုယ့် script မှာ ပိုပါနေတဲ့
  feature တွေ; ဆရာ binary မှာ ရှိ/မရှိ မသိရဘူး (မမြင်ရလို့)။

---

## 2. Self-containment gaps — install/setup အချိန်မှာ internet ကနေ ဆွဲတာ

| Component | Source (file:line) | Mirror ရှိလား? |
|---|---|---|
| One-line install | `install.sh:15` `RAW_BASE=".../YOUR_GITHUB/kok-manager/main"` | ❌ **placeholder မပြင်ရသေးဘူး** — workspace copy က ဒီအတိုင်း သုံးလို့ မရဘူး။ `gh_publish.py` က upload လုပ်တုန်း `YOUR_GITHUB` ကို login နဲ့ လဲပေးတယ်, published copy ကတော့ အဆင်ပြေတယ်။ |
| apt packages | `install.sh`: openssh-server, curl; `kok-menu.sh: apt_install` (stunnel4, nginx, build tools) | ✅ distro repo — ပြဿနာ မဟုတ် |
| Go toolchain (dnstt build လမ်းကြောင်း) | `kok-menu.sh:515-516` `go.dev/dl/go1.22.12` fallback `dl.google.com/go` | ❌ external, version pin ပါတယ် (1.22.12), tools-v1 မှာ mirror မရှိ |
| dnstt-server binary | `kok-menu.sh:532` `$DNSTT_REL/dnstt-server-linux-$arch`, `DNSTT_REL` = ကိုယ့် tools-v1 release (`kok-menu.sh:570`) | ✅ ကိုယ့် release (connector note အရ tools-v1 မှာ amd64/arm64 ရှိ, 2026-11-08 စစ်ပြီး — **ဒီ audit က local file ပဲ စစ်လို့ ပြန် verify မလုပ်ထားဘူး**, release page မှာ အတည်ပြုဖို့ လို) |
| dnstt source fallback | `kok-menu.sh:542-543` `git clone Mygod/dnstt` fallback `gharib-uk/dnstt` | ❌ သူများ repo (prebuilt မရမှ သုံးတဲ့ လမ်းကြောင်း) |
| badvpn (source build) | `kok-menu.sh:940` `git clone ambrop72/badvpn` + cmake build | ❌ **mirror လုံးဝ မရှိ** — install တိုင်း source ကနေ build ရတယ်, အနှေးဆုံး + အပျက်လွယ်ဆုံး အဆင့် |
| udp-custom binary | `kok-menu.sh:989` `raw.githubusercontent.com/http-custom/udp-custom/main/bin/udp-custom-linux-amd64` | ❌ `@main` unpinned, checksum မရှိ, mirror မရှိ; **amd64 ပဲ ရတယ်**, arm64 ဆို ငြင်းတယ် (`kok-menu.sh:~985`) |
| falconproxy binary | `kok-menu.sh:1113` `$DNSTT_REL/falconproxy-linux-$arch` (ကိုယ့် tools-v1) | ✅ ကိုယ့် release; fallback: `$KOK_RAW/wsproxy.go` (ကိုယ့် repo, `kok-menu.sh:915`) + go build — ကိုယ်ပိုင်ပဲ |
| ZiVPN binary | `kok-menu.sh:1239` `github.com/zahidbd2/udp-zivpn/releases/download/udp-zivpn_1.4.9/...` | ⚠️ version pin ပါတယ် (1.4.9) ဒါပေမဲ့ သူများ repo, checksum မရှိ, mirror မရှိ |
| X-UI panel | `kok-menu.sh:1311` `cdn.jsdelivr.net/gh/mhsanaei/3x-ui@master/install.sh` → `bash` နဲ့ run | ❌ **အန္တရာယ် အကြီးဆုံး**: `@master` unpinned, checksum မရှိ, သူများ installer ကို root နဲ့ တိုက်ရိုက် run တာ |
| Runtime calls (ပုံမှန်) | `pub_ip` → ifconfig.me (`kok-menu.sh:135`, hostname -I fallback ပါ); speedtest → speed.cloudflare.com (`:1414`); Cloudflare API (`:1488-1491`, user token သုံးတာ) | ✅ ဒါတွေက function အတွက် လိုအပ်တဲ့ runtime call တွေ, dependency မဟုတ် |
| Serial keys file | workspace `keys.txt` (3 keys ရှိ — **value တွေ ဒီ report မှာ မပါဘူး**) | ⚠️ `gh_publish.py` က `keys.txt` ကို upload **မလုပ်ဘူး** (ကောင်းတယ်)၊ ဒါပေမဲ့ README က "folder တစ်ခုလုံး GitHub တင်" လို့ ရေးထားလို့ manual upload လုပ်ရင် keys.txt ပါ public ဖြစ်သွားနိုင်တယ် |

**ဆရာ ပိတ်ရင် အထိဆုံးအချက်:** X-UI (`@master` remote script) နဲ့ badvpn
(source build) နဲ့ udp-custom (upstream `@main`) — ဒီ ၃ ခု (ဆရာ repo
မဟုတ်ပေမဲ့) သူများ server မှီခိုနေတယ်။ dnstt + falconproxy ကတော့ ကိုယ့်
tools-v1 mirror ရှိလို့ လုံခြုံပြီ။

---

## 3. Always-run gaps — service သေသွားရင် / reboot ပြီးရင် ပြန်လာမလား

ကိုယ်ရေး systemd unit ၆ ခု (`Restart=always` ပါ):

| Service | Unit (kok-menu.sh) | Restart | Enabled |
|---|---|---|---|
| dnstt.service | `:621-633` | ✅ `always` (`:627`) | ✅ (`:741`) |
| kok-dtproxy.service | `:822-832` | ✅ `always` (`:828`) | ✅ (`:836`) |
| badvpn-udpgw.service | `:951-961` | ✅ `always` (`:957`) | ✅ (`:965`) |
| udp-custom.service | `:1006-1018` | ✅ `always` (`:1012`) | ✅ (`:1021`) |
| falconproxy.service | `:1128-1138` | ✅ `always` (`:1134`) | ✅ (`:1144`) |
| zivpn.service | `:1267-1282` | ✅ `always` (`:1273`) | ✅ (`:1284`) |

**`Restart=always` မပါတဲ့ service တွေ:**

- **stunnel4 (SSL Tunnel, port 444)** — ကိုယ့် unit မရေးဘူး။ `ENABLED=1`
  ပဲ `/etc/default/stunnel4` မှာ ပြင်တယ် (`kok-menu.sh:1058-1061`)၊
  `systemctl enable stunnel4` ကို အတိအကျ မခေါ်ဘူး၊ `Restart` override
  မရှိဘူး။ crash ရင် ပြန်မလာဘူး။ reboot ပြီးရင် distro default enablement
  ကို အားကိုးရတယ် (verify မလုပ်ထားဘူး)။
- **nginx** — distro unit, install အချိန် `enable --now` လုပ်တယ်
  (`:1203`)၊ `Restart` override မရှိဘူး။ crash ရင် ပြန်မလာဘူး။
- **x-ui** — unit ကို 3x-ui installer (external) က ပိုင်တယ်; kok-manager က
  `Restart`/enabled မှန်မမှန် ဘယ်တော့မှ မစစ်ဘူး။ local file ကနေ verify
  လို့ မရဘူး။
- **sshd** — `install.sh` က `enable --now ssh` လုပ်တယ်၊ `Restart=always`
  မရှိဘူး။ sshd သေရင် remote access အကုန် ပျက်တယ်, ပြန်လာမယ့် mechanism
  မရှိဘူး။

**Watchdog မရှိဘူး:**

- Service တွေ တကယ် run နေလား မိနစ်တိုင်း/နာရီတိုင်း စစ်ပြီး ပြန် run
  ပေးတဲ့ script repo ထဲမှာ မရှိဘူး။ unit တစ်ခုချင်းစီရဲ့ `Restart=always`
  ပဲ အားကိုးရတယ် (အပေါ် ၄ ခုက အဲ့ဒါတောင် မပါဘူး)။
- `kok-limit.sh` (မိနစ်တိုင်း) / `kok-expire.sh` (နာရီတိုင်း) က cron
  ကို အားကိုးတယ် — cron သေသွားရင် ဘယ်သူမှ ပြန် run မပေးဘူး။

**Reboot ပြီးရင် ပျောက်တဲ့ iptables rule တွေ:**

- repo ထဲမှာ `iptables-persistent` / `netfilter-persistent` /
  `iptables-save` ဘယ်နေရာမှ မရှိဘူး — **rule တွေ reboot မှာ မသိမ်းဘူး**။
- Bandwidth (kokbw) rule: `kok-limit.sh` က မိနစ်တိုင်း ပြန်ထည့်တယ်
  (reboot ပြပြီး ၁ မိနစ်အတွင်း ပြန်လာတယ်)၊ counter ပမာဏက `bw.state`
  မှာ သိမ်းထားလို့ မပျက်ဘူး — ဒါက အဆင်ပြေတယ်။
- **Torrent block rule: reboot ပြီးရင် တိတ်တဆိတ် ပျောက်သွားတယ်။**
  `torrent_on` (`kok-menu.sh:1425`) က တစ်ခါပဲ rule ထည့်တယ်, ပြန်ထည့်တဲ့
  mechanism မရှိဘူး။ status check က OFF လို့ မှန်မှန်ပြတယ်, ဒါပေမဲ့ user
  ရဲ့ "block ထားချင်တယ်" ဆိုတဲ့ ရည်ရွယ်ချက် ပျောက်သွားတယ်။
- DNSTT unit က `:53` ကို တိုက်ရိုက် bind တယ် — boot အချိန်မှာ တခြား
  process (ဥပမာ systemd-resolved ပြန် enable ဖြစ်သွားရင်) port 53 ကို
  အရင် ယူသွားရင် dnstt က crash-loop ဖြစ်မယ် (`Restart=always` နဲ့ ၃ စက္ကန့်
  တိုင်း ပြန် try နေမယ်, ဘယ်တော့မှ မအောင်ဘူး)။ setup အချိန်မှာ port စစ်တာ
  ရှိတယ်, boot အချိန်မှာ guard မရှိဘူး။

---

## 4. Dead code / bug / မစစ်ရသေးတဲ့ လမ်းကြောင်း

### Bug — ပြင်းထန်တယ်

- **B1 — `dnstt_choose_key` define မလုပ်ထားဘူး** (`kok-menu.sh:856` မှာ
  ခေါ်တယ်, file တစ်လျှောက် definition မရှိဘူး)။ DT Proxy setup လုပ်တုန်း
  DNSTT `server.key` မရှိရင် ဒီ function ကို ခေါ်တယ် → `command not found`,
  `priv` လွတ်သွားပြီး "Cancelled." ဖြစ်တယ်။ ဆိုလိုတာက **DT Proxy ကို
  DNSTT မတပ်ပဲ သီးခြား setup လုပ်လို့ မရဘူး** — fallback လမ်းကြောင်း
  သေနေတယ်။ (DNSTT key ရှိနေရင် ဒီ code ကို မရောက်ဘူး, အဲ့ဒါကြောင့်
  သတိမထားမိတာ ဖြစ်နိုင်တယ်။)

### Bug — အလယ်အလတ်

- **B2 — `users.db` / `bw.state` မှာ lock မရှိဘူး။** menu,
  `kok-expire.sh` (နာရီတိုင်း), `kok-limit.sh` (မိနစ်တိုင်း) သုံးခုလုံး
  lock (`flock`) မသုံးပဲ ဖတ်/ရေး လုပ်တယ်။ `kok-expire.sh` က DB ကို
  mktemp + `mv` နဲ့ တစ်ခါတည်း အစားထိုးတယ် — menu က အဲ့ဒီအချိန် user
  ထည့်နေရင် update ပျောက်သွားနိုင်တယ်။
- **B3 — `wsproxy.go` frame size limit မရှိဘူး။** `readFrame` က client
  ပို့တဲ့ length အတိုင်း `make([]byte, length)` လုပ်တယ် — မကောင်းတဲ့
  client က ကြီးတဲ့ length ပြောရင် proxy process OOM ဖြစ်ပြီး သေမယ်။
  read timeout လည်း မရှိဘူး (idle connection ထာဝရ ကိုင်ထားနိုင်တယ်)။
  systemd `Restart=always` က ပြန် run ပေးမယ်, ဒါပေမဲ့ crash ကိုက
  ကာကွယ်လို့ ရတယ်။

### သေးသေးလေးတွေ

- `ssltunnel_uninstall` (`kok-menu.sh:~1071`): `kok.conf` + `kok.pem` ပဲ
  ဖျက်တယ်, `kok.key` / `kok.crt` ကျန်နေတယ်။
- `uninstall()` (`kok-menu.sh:~1678`): `systemctl disable --now
  kok-dnstt...` စာကြောင်း နှစ်ခါ ထပ်နေတယ် (cosmetic)။ kokbw iptables
  rule တွေ ဖျက်တာ မလုပ်ဘူး (`torrent_off` ပဲ ခေါ်တယ်) — rule ကျန်နေမယ်။
  `/var/log/kok-manager.log` ဖျက်တာ မလုပ်ဘူး။
- `restore_accounts` (`kok-menu.sh:~1655`): backup line အပြည့်အစုံ ပြန်
  ထည့်တယ် (bandwidth ပါတယ်)၊ ဒါပေမဲ့ `bw_rule_add` မခေါ်ဘူး —
  မိနစ်တိုင်း `kok-limit.sh` ပြန်ထည့်တာကို အားကိုးရတယ် (၁ မိနစ်အတွင်း
  ပြန်လာတယ်)။
- `wsproxy_install` message: "Fetching available versions from GitHub..."
  လို့ ပြပြီး version က hardcode (1/2/3) — စာနဲ့ အလုပ်မကိုက် (cosmetic)။
- `gh_update.py`: commit message အမြဲ "Update {name}: add DNSTT (SlowDNS)
  with custom private key" — update တိုင်း ဒီစာပဲ (cosmetic/stale)။
- `gh_publish.py` step 2: ဆရာ repo (`nyeinkokoaung404/channel404-manager`)
  ကို fork လုပ်တယ် — clean-room manager အတွက် အခု မလိုတော့ဘူး, ဆရာ repo
  နဲ့ အဆက်အစပ် ကျန်နေတယ်။
- `check_activation`: `keys.txt` ပျက်သွားရင် saved hash နဲ့ ဘယ် key မှ
  မကိုက်တော့ဘူး → server က re-activation တောင်းမယ် (edge case)။
- `install.sh` first-run: `exec kok-menu.sh </dev/tty` — TTY မရှိတဲ့
  install (pipe) မှာ fail နိုင်တယ်။

### TODO / dead code

- `TODO` / `FIXME` / `XXX` / `HACK` — ဘယ် file မှာမှ မတွေ့ဘူး။
- Dead code အထင်အရှား မတွေ့ဘူး (legacy `kok-dnstt` unit migration code
  `kok-menu.sh:642-649` က ရည်ရွယ်ချက်ရှိရှိ ထားတာ — v2 ကနေ migrate
  လုပ်ဖို့)။

### Live စစ်တာ မဟုတ်လို့ အတည်မပြုနိုင်တာ (မစစ်ရသေးဘူး)

- ဒီ tree အတိုင်း VPS မှာ တကယ် ပြန် run ကြည့်တာ **မလုပ်ရသေးဘူး**။
- DNSTT live test **မလုပ်ရသေးဘူး** — `dnstt_derive_pub` (openssl DER),
  `dnstt_pub_from_run` (probe run), badvpn source build, Go toolchain
  install လမ်းကြောင်း, udp-custom (arm64 ငြင်းတာ) — ဘယ်ဟာမှ live
  verify မလုပ်ထားဘူး။
- `bash -n` syntax check ကို ဒီ audit မှာ မလုပ်ထားဘူး (report-only task) —
  code ပြင်တဲ့အခါ အရင် run သင့်တယ်။
- tools-v1 release ထဲက asset စာရင်း (dnstt-server + falconproxy,
  amd64/arm64) က 2026-11-08 connector note အရ — ဒီ audit က local file
  ပဲ ကြည့်လို့ ပြန် verify မလုပ်ထားဘူး။

---

## လုပ်သင့်တဲ့ အစဉ် (အကြံပြုချက်, code မရေးရသေးဘူး)

1. **G1 orphan re-register** — `create_account` + `restore_accounts` +
   `pick_user` မှာ ဆရာ v1.0.5 ပုံစံ y/n flow ထည့် (အရေးအကြီးဆုံး gap)။
2. **B1 `dnstt_choose_key`** — function အမှန် ရေး (သို့) DT Proxy setup က
   key မရှိရင် အသစ် ထုတ်တဲ့ လမ်း ထည့်။
3. **Self-containment** — badvpn / udp-custom / zivpn binary တွေ ကိုယ့်
   tools-v1 ထဲ mirror လုပ်; X-UI installer ကို version pin လုပ် (သို့)
   ကိုယ့် mirror ကနေ ဆွဲ; `install.sh:15` RAW_BASE placeholder ကို
   KOKOWNER နဲ့ ပြင်။
4. **Always-run** — stunnel4 / nginx / sshd အတွက် `Restart=always`
   override; torrent rule ကို boot/cron မှာ ပြန်ထည့်တဲ့ mechanism;
   service တွေ အသက်ရှင်လား စစ်တဲ့ watchdog တစ်ခု။
5. **B2/B3 hardening** — `users.db` write မှာ `flock`; wsproxy frame
   size cap + read timeout။
6. Live verify — VPS မှာ `bash -n` → install → DNSTT → DT Proxy
   standalone → orphan re-register (G1 ပြင်ပြီးမှ) အစဉ် စစ်။
