---

title: "如何从零开始用vps搭建代理节点（自存）"
date: 2026-12-17T14:46:00+08:00
draft: false

---

这篇记录我在一台日本东京的 VPS 上从零搭建代理节点的全过程：先装 VLESS + REALITY，再加 Hysteria2，最后给 Clash Meta 配上国内直连分流。中间踩了几个很典型的坑，一并写出来，照着做可以少走弯路。

最终效果：手机 Clash Meta 里有两个节点，Reality 走 TCP 443，HY2 走 UDP 443；国内网站直连，国外网站走节点。两个协议互为备份，TCP 被运营商临时拦截时切 HY2，UDP 被限速时切 Reality。

文中所有 IP、UUID、密码都是占位符，实际值只存在服务器上。

## 一、准备工作

需要一台有公网 IP 的 VPS，我这台配置很低：Debian 12、1 核、约 470MiB 内存、10G 硬盘。内存小，所以全程不用 Docker，原生安装加 systemd 管理服务。

最好用你的本地终端 SSH 登录：

```powershell
ssh -p 你的SSH端口 root@你的服务器IP
```

登录后第一件事改 root 密码，这样方便后续操作：

```bash
passwd
```

然后检查现有环境，确认机器是干净的、443 端口没被占用。如果已经了解自己的服务器配置，只敲这四条短命令就够了：

```bash
cat /etc/os-release
free -h
ss -tlnp
ss -ulnp | grep 443
```

如果不清楚自己的服务器配置，可以把下面整段复制粘贴执行，它只读取系统、资源、网络、端口、服务和已有程序信息，不会修改服务器：

```bash
{
echo "===== 系统 ====="
grep -E '^(PRETTY_NAME|VERSION_ID)=' /etc/os-release
uname -m
uname -r
uptime
echo
echo "===== CPU / 内存 / 磁盘 ====="
nproc
grep -m1 "model name" /proc/cpuinfo
free -h
df -hT /
echo
echo "===== 网络 ====="
ip -brief address
ip route
echo
echo "===== 监听端口 ====="
ss -tulnp
echo
echo "===== 正在运行的服务 ====="
systemctl --type=service --state=running --no-legend --no-pager | awk '{print $1}'
echo
echo "===== Docker ====="
if command -v docker >/dev/null 2>&1; then
  docker --version
  docker ps -a
else
  echo "Docker 未安装"
fi
echo
echo "===== 已有代理或 Web 程序 ====="
for cmd in xray sing-box v2ray trojan-go hysteria hysteria2 ss-server nginx caddy haproxy; do
  if command -v "$cmd" >/dev/null 2>&1; then
    echo "$cmd: $(command -v "$cmd")"
  fi
done
ps aux | grep -E '[x]ray|[s]ing-box|[v]2ray|[t]rojan|[h]ysteria|[s]s-server' || true
ls -ld /etc/xray /usr/local/etc/xray /etc/sing-box /etc/v2ray 2>/dev/null || true
echo
echo "===== 防火墙状态 ====="
if command -v ufw >/dev/null 2>&1; then
  ufw status verbose
else
  echo "UFW 未安装"
fi
systemctl is-active nftables 2>/dev/null || true
systemctl is-active firewalld 2>/dev/null || true
}
```

看输出主要确认四件事：系统版本和架构、内存够不够、443 的 TCP/UDP 有没有被占用、有没有已经装好的代理程序（有的话优先接续，不要覆盖重装）。

## 二、安装 Xray（VLESS + REALITY）

协议选 VLESS + REALITY + Vision。Reality 不需要自己的域名和证书，它借用一个真实网站的 TLS 握手做伪装，流量看起来像正常访问那个网站。

### 坑一：Xray 新版和 Clash Meta 不兼容

安装前先确认客户端和服务端版本是否兼容。我用的是 Clash Meta（Mihomo 内核），查 Mihomo 文档得知：Xray v26.7.11 之后故意改了 Reality 握手，Mihomo 明确不兼容这个版本之后的 Xray，装最新版会一直握手失败。所以直接用官方安装脚本装兼容的 v26.3.27，不要装最新版：

```bash
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install --version v26.3.27 --force
xray version
```

装完用 `xray version` 确认版本号对。之后这个版本不要自动升级，升级了 Clash Meta 就连不上。

### 生成服务端配置

写一个脚本生成 UUID、X25519 密钥对和 short-id，并写出服务端配置。凭据只保存在服务器的 `/root/reality-node.txt`，权限 600：

```bash
cat > /root/setup_xray.py <<'PY'
import json, secrets, subprocess, uuid

uid = str(uuid.uuid4())
out = subprocess.check_output(["xray", "x25519"], text=True)
priv = [l.split(":", 1)[1].strip() for l in out.splitlines()
        if l.lower().startswith("private")][0]
pub = [l.split(":", 1)[1].strip() for l in out.splitlines()
       if "password" in l.lower() or l.lower().startswith("public")][0]
short_id = secrets.token_hex(4)

config = {
    "log": {"loglevel": "warning"},
    "inbounds": [{
        "listen": "0.0.0.0",
        "port": 443,
        "protocol": "vless",
        "settings": {
            "clients": [{"id": uid, "flow": "xtls-rprx-vision"}],
            "decryption": "none"
        },
        "streamSettings": {
            "network": "raw",
            "security": "reality",
            "realitySettings": {
                "target": "www.cloudflare.com:443",
                "serverNames": ["www.cloudflare.com"],
                "privateKey": priv,
                "shortIds": [short_id]
            }
        },
        "sniffing": {"enabled": True,
                     "destOverride": ["http", "tls", "quic"],
                     "routeOnly": True}
    }],
    "outbounds": [
        {"protocol": "freedom", "tag": "direct"},
        {"protocol": "blackhole", "tag": "block"}
    ],
    "routing": {"rules": [
        {"type": "field", "ip": ["geoip:private"], "outboundTag": "block"}
    ]}
}
open("/usr/local/etc/xray/config.json", "w").write(json.dumps(config, indent=2))
open("/root/reality-node.txt", "w").write(
    f"uuid: {uid}\npublic-key: {pub}\nshort-id: {short_id}\nsni: www.cloudflare.com\n")
print("xray config written")
PY
python3 /root/setup_xray.py
chmod 600 /root/reality-node.txt
chown root:xray /usr/local/etc/xray/config.json
chmod 640 /usr/local/etc/xray/config.json
```

脚本里 `target` 和 `serverNames` 的 `www.cloudflare.com` 如果换成别的站，第三节客户端配置里的 `servername` 要同步换成同一个。

### 坑二：伪装站选择

我一开始选的伪装站是 `www.microsoft.com`，参数全对、密钥全对，握手就是失败。原因是微软站的 TLS 证书记录超过 Reality 的 8192 字节上限，握手直接被拒。

选伪装站前先用 Xray 自带工具测证书链长度，选小的：

```bash
xray tls ping www.cloudflare.com
xray tls ping www.apple.com
```

我测出来 Cloudflare 约 2529 字节，Apple 约 3228 字节，都远低于上限，最后用了 Cloudflare。

启动并验证：

```bash
xray run -test -config /usr/local/etc/xray/config.json
systemctl restart xray
systemctl is-active xray
ss -tlnp | grep 443
```

看到 `Configuration OK` 和 `active`，且 443 在监听，服务端就好了。

## 三、生成 Clash Meta 客户端配置

再写一个脚本，读服务器上的节点参数，生成 Clash Meta 的 YAML。字段按 Mihomo 官方文档写：

```bash
cat > /root/make_clash.py <<'PY'
import urllib.request

vals = {}
for line in open("/root/reality-node.txt"):
    if ":" in line:
        k, v = line.split(":", 1)
        vals[k.strip()] = v.strip()
ip = urllib.request.urlopen("https://api.ipify.org", timeout=5).read().decode().strip()

yaml = f"""mixed-port: 7890
allow-lan: false
mode: rule
log-level: info
ipv6: false
geodata-mode: true
geo-auto-update: true
unified-delay: true
tcp-concurrent: true
proxies:
  - name: Reality
    type: vless
    server: {ip}
    port: 443
    uuid: "{vals['uuid']}"
    network: tcp
    udp: true
    tls: true
    flow: xtls-rprx-vision
    packet-encoding: xudp
    encryption: ""
    servername: www.cloudflare.com
    alpn:
      - h2
      - http/1.1
    client-fingerprint: chrome
    reality-opts:
      public-key: "{vals['public-key']}"
      short-id: "{vals['short-id']}"
proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - Reality
      - DIRECT
rules:
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR6,::1/128,DIRECT,no-resolve
  - DOMAIN-SUFFIX,localhost,DIRECT
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - GEOSITE,cn,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
"""
open("/root/config.yaml", "w").write(yaml)
print("written /root/config.yaml")
PY
python3 /root/make_clash.py
```

 `servername: www.cloudflare.com` 要和第二节服务端伪装站保持一致，换伪装站时两边一起换。

### 把配置传到手机

如果你想两个节点加完再测试，可以先跳过这一步，最后再看这里。配置文件带凭据，用临时 HTTP 服务加随机文件名传到手机，扫码或手敲地址下载，5 分钟自动关闭：

```bash
TOKEN=$(openssl rand -hex 16)
rm -rf /tmp/share
mkdir -p /tmp/share
cp /root/config.yaml /tmp/share/$TOKEN.yaml
echo "http://$(curl -4 -s https://api.ipify.org):18080/$TOKEN.yaml" > /root/url.txt
qrencode -t UTF8 -m 2 < /root/url.txt
timeout 300 python3 -m http.server 18080 --bind 0.0.0.0 --directory /tmp/share
```

两个注意点：下载前先关手机上的 Clash，不然下载请求会走那个还没配好的节点；PowerShell 终端渲染二维码会变形扫不了，扫不了就把地址缩短后在手机浏览器手敲。文件名是自己定的，先把配置复制成一个短名字：

```bash
cp /root/config.yaml /tmp/share/x.yaml
```

然后手机浏览器手敲 `http://服务器IP:18080/x.yaml` 就能下载，`x.yaml` 就是上一步自己起的名字，起什么名地址里就写什么。

下载完立刻清理临时文件：

```bash
rm -rf /tmp/share /root/url.txt
```

导入 Clash Meta 后选中节点，打开 Google 和 YouTube 验证。再看一眼 Clash 日志：国内域名应该显示 `match GeoSite(cn) using DIRECT`，Google 显示 `match Match using Proxy`，分流就生效了。

## 四、再加一个 Hysteria2 节点

Reality 走 TCP，运营商线路抽风时可能整段超时，虽然切换一下手机网络就恢复了，但还是不如有个走 UDP 的 HY2 备用稳定。

Hysteria2 基于 QUIC，速度上限高。装官方版：

```bash
bash <(curl -fsSL https://get.hy2.sh/)
hysteria version
```

我装的是 v2.14.1。Clash Meta 支持 Hysteria2，只用最基础的字段就不会有兼容问题。

HY2 需要 TLS 证书。没有域名就用自签证书，客户端用证书指纹固定来验证，比单纯跳过验证安全。下面的脚本一次生成密码、证书和服务端配置，密码只存在服务器上：

```bash
python3 - <<'PY'
import secrets, subprocess

password = secrets.token_urlsafe(24)
subprocess.run(["openssl", "req", "-x509", "-nodes", "-newkey", "ec",
                "-pkeyopt", "ec_paramgen_curve:prime256v1", "-days", "3650",
                "-keyout", "/etc/hysteria/server.key",
                "-out", "/etc/hysteria/server.crt",
                "-subj", "/CN=www.bing.com",
                "-addext", "subjectAltName=DNS:www.bing.com"],
               check=True, capture_output=True)

fp = subprocess.check_output(
    ["openssl", "x509", "-noout", "-fingerprint", "-sha256",
     "-in", "/etc/hysteria/server.crt"], text=True).strip().split("=", 1)[1]

config = f"""listen: :443
tls:
  cert: /etc/hysteria/server.crt
  key: /etc/hysteria/server.key
auth:
  type: password
  password: {password}
masquerade:
  type: proxy
  proxy:
    url: https://www.bing.com/
    rewriteHost: true
"""
open("/etc/hysteria/config.yaml", "w").write(config)
open("/root/hy2-node.txt", "w").write(
    f"password: {password}\nsni: www.bing.com\nfingerprint: {fp}\n")
print("hy2 config written")
PY
chown hysteria:hysteria /etc/hysteria/config.yaml /etc/hysteria/server.key /etc/hysteria/server.crt
chmod 640 /etc/hysteria/config.yaml /etc/hysteria/server.key
chmod 644 /etc/hysteria/server.crt
chmod 600 /root/hy2-node.txt
```

`www.bing.com` 在脚本里出现三处（证书 CN、subjectAltName、masquerade 目标），要换成别的站三处一起换。

启动并验证：

```bash
systemctl enable --now hysteria-server
systemctl is-active hysteria-server
ss -ulnp | grep 443
journalctl -u hysteria-server -n 10 --no-pager
```

日志出现 `server up and running`、UDP 443 在监听就好了。

### 把 HY2 加进 Clash 配置

在原来的配置文件里插入 HY2 节点，并加进 Proxy 组。改之前先备份：

```bash
cp /root/config.yaml /root/config.yaml.bak-before-hy2
python3 - <<'PY'
import urllib.request

vals = {}
for line in open("/root/hy2-node.txt"):
    if ":" in line:
        k, v = line.split(":", 1)
        vals[k.strip()] = v.strip()
ip = urllib.request.urlopen("https://api.ipify.org", timeout=5).read().decode().strip()

s = open("/root/config.yaml", encoding="utf-8").read()
assert "HY2" not in s, "already added"
assert s.count("      - Reality\n") == 1, "group entry not found"

block = f"""  - name: HY2
    type: hysteria2
    server: {ip}
    port: 443
    password: "{vals['password']}"
    sni: {vals['sni']}
    skip-cert-verify: true
    fingerprint: "{vals['fingerprint']}"
    alpn:
      - h3
"""
s = s.replace("proxy-groups:", block + "proxy-groups:", 1)
s = s.replace("      - Reality\n",
              "      - Reality\n      - HY2\n", 1)
open("/root/config.yaml", "w", encoding="utf-8").write(s)
print("hy2 added to config.yaml")
PY
grep -c HY2 /root/config.yaml
```

再用第三节的临时下载方法把新配置传到手机导入，选中 HY2 测延迟、开 Google，正常就完成了。

## 五、日常维护要点

- Xray 不要自动升级，停在 v26.3.27 保证 Clash Meta 能连；Hysteria2 可以正常更新。
- 两个服务的日志级别保持 warning，排查问题时临时改 info，查完改回来。
- 凭据文件都在服务器 `/root/` 下且权限 600：`reality-node.txt`、`hy2-node.txt`、`config.yaml`。重跑 `setup_xray.py` 会重新生成 UUID 和密钥，旧客户端配置随之失效，不要随手重跑。
- 测速没数字不等于节点挂了，先看 Clash 日志和实际打开网页。延迟数字只在同一测试口径下可比。
- 连不上先切换手机网络复测，运营商线路临时问题很常见，不要一上来就改服务器配置。
- 临时下载服务用完就清理，不要把带凭据的配置长期挂在 HTTP 上。

到这里，一台低配 VPS 上就有了 Reality + HY2 双协议节点和国内分流，日常用足够了。