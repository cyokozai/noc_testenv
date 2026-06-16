# noc_testenv

会場 NOC 用 **DNS / NW SoT / 監視スタック** の検証&デプロイ用リポジトリ。
Ubuntu Server 24.04 + Docker CE + Ansible で構築。

> **Phase 1**(本リポジトリ現状): 単一 VM 上に全サービスを集約しデプロイ可能な状態。
> **Phase 2** (次回イベント): PC1/PC2 機能分割 + VRRP 2-group + Kea HA + DB DR。
> → 詳細は [`docs/architecture-future.md`](docs/architecture-future.md)

---

## 構成サービス一覧 (Phase 1)

| サービス | コンテナ | 公開ポート | 認証 | プロジェクトパス |
|---|---|---|---|---|
| **CoreDNS** | `coredns` | 53/udp, 53/tcp, 9153/tcp | — | `/opt/noc/coredns/` |
| **NetBox** | `netbox-docker-netbox-1` ほか 4 | 8000 | `admin` / `NocAdmin2026!` | `/opt/noc/netbox-docker/` |
| **Prometheus** | `prometheus` | 9090 | — | `/opt/noc/monitoring/` |
| **Grafana** | `grafana` | 3000 | `admin` / `admin` | `/opt/noc/monitoring/` |
| **node-exporter** | `node-exporter` | (内部 :9100) | — | `/opt/noc/monitoring/` |
| **Shumoku** | `shumoku` | 8080 | — (UI 設定) | `/opt/noc/shumoku/` |
| Kea DHCP | (未デプロイ) | — | — | Phase 2 |

### Docker ネットワーク構成

| ネットワーク | 接続コンテナ | 役割 |
|---|---|---|
| `noc` (bridge, external) | coredns, prometheus, grafana, node-exporter, netbox, netbox-worker, shumoku | サービス間の名前解決経路 |
| `netbox-docker_default` | netbox, netbox-worker, postgres, redis, redis-cache, shumoku | NetBox スタック内部 + Shumoku → NetBox 経路 |
| `server_default` | shumoku | Shumoku デフォルト |

---

## 前提条件

### ハードウェア
- GMKtec mini PC (Ryzen 7640HS / 16GB DDR5 / 1TB NVMe / dual 2.5GbE) × 1〜2
- USB メモリ (Ubuntu Server 24.04 LTS インストールメディア)

### オペレータ手元 (Ansible runner)
- macOS / Linux
- Ansible >= 2.16 (`brew install ansible` 等)
- SSH 鍵: `~/.ssh/cyokozai-neginoc-iwscshizuoka` (Server チーム配布、`chmod 600`)
- 本リポジトリの clone

### ネットワーク (本番想定)

| VLAN | 用途 | IPv4 prefix | GW | IPv6 prefix | 備考 |
|---|---|---|---|---|---|
| 10 | management | 10.26.10.0/24 | 10.26.10.1 | 2001:0d90:10::/64 | AP へは tagged |
| 20 | customer | 10.26.20.0/22 | 10.26.20.1 | 2001:0d90:20::/64 | AP へは untagged |
| 30 | server | 10.26.30.0/24 | 10.26.30.1 | 2001:0d90:30::/64 | DNS/DHCP/監視 配置 |

### サーバ IP (Phase 2 想定)

| ホスト | IP | 役割 |
|---|---|---|
| sv-noc-01 (PC1) | 10.26.30.10 | DNS/DHCP active |
| sv-noc-02 (PC2) | 10.26.30.11 | DNS/DHCP standby + 監視 stack |
| VIP1 (VRRP G1) | 10.26.30.20 | PC1 master 経路 |
| VIP2 (VRRP G2) | 10.26.30.21 | PC2 master 経路 |

検証段階の VM は `10.1.128.170/24` (management LAN) で疎通中。

---

## 当日デプロイ手順

### 0. 前日までの準備

| やること | コマンド / 補足 |
|---|---|
| Ubuntu Server 24.04 LTS ISO 取得 | <https://ubuntu.com/download/server> |
| USB メモリに書き込み | `sudo dd if=ubuntu-24.04-live-server-amd64.iso of=/dev/diskN bs=4M status=progress` or balenaEtcher |
| SSH 鍵を配置 | `~/.ssh/cyokozai-neginoc-iwscshizuoka` (chmod 600) |
| 本リポジトリを clone | `git clone git@github.com:cyokozai/noc_testenv.git` |
| Ansible collection 導入 | `cd ansible && ansible-galaxy collection install -r requirements.yml -p collections` |

### 1. ハードウェア設置

1. GMKtec mini PC を NOC ラックに搬入し、電源接続
2. NIC1 (eth0) を core-sw の server VLAN (VLAN 30) ポートに接続
3. (必要なら) NIC2 を management VLAN へ予備接続

### 2. OS インストール

1. USB を挿入し電源 ON、BIOS で USB ブート優先に設定
2. Ubuntu Server 24.04 インストーラに従う:
   - **User**: `cyokozai`
   - **Hostname**: `sv-noc-01` (or `sv-noc-02`)
   - **Install OpenSSH server**: ✅
   - **Import SSH identity**: GitHub username = `cyokozai` (または手動で公開鍵貼付)
3. インストール完了後 USB を抜き再起動

### 3. ネットワーク初期設定 (VM コンソール)

```bash
sudo vim /etc/netplan/50-cloud-init.yaml
```

```yaml
network:
  version: 2
  ethernets:
    eth0:
      addresses: [10.26.30.10/24]   # PC2 は .11
      routes:
        - to: default
          via: 10.26.30.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]   # デプロイ後は自分自身に変える
```

```bash
sudo netplan apply
ip -4 addr show eth0
ping 10.26.30.1
```

### 4. オペレータ機から SSH 疎通確認

```bash
ssh -i ~/.ssh/cyokozai-neginoc-iwscshizuoka cyokozai@10.26.30.10
exit
```

### 5. inventory の更新

`ansible/inventory/hosts.yml` の `ansible_host` を `10.26.30.10` (PC1) または `10.26.30.11` (PC2) に変更。
**検証段階の `10.1.128.170` のまま残さないこと**(本番用 inventory に切替)。

```yaml
sv-noc-01:
  ansible_host: 10.26.30.10
  ansible_user: cyokozai
  ansible_ssh_private_key_file: ~/.ssh/cyokozai-neginoc-iwscshizuoka
```

### 6. Ansible 疎通テスト

```bash
cd ansible
ansible all -m ping
```

→ `pong` が返れば OK。

### 7. デプロイ実行

#### 一括デプロイ
```bash
ansible-playbook site.yml
```

#### 段階デプロイ (推奨)
```bash
ansible-playbook bootstrap.yml         # Docker CE + 共通パッケージ
ansible-playbook deploy-coredns.yml    # CoreDNS
ansible-playbook deploy-netbox.yml     # NetBox + Postgres + Redis (~5-10 分)
ansible-playbook deploy-monitoring.yml # Prometheus + Grafana + node-exporter
ansible-playbook deploy-shumoku.yml    # Shumoku
```

> **NetBox は初回起動に 2〜5 分かかる**(マイグレーション + superuser 作成)。
> `Wait for NetBox HTTP to respond` タスクが最大 5 分待つ設計。

### 8. 動作検証

```bash
# === DNS ===
dig @10.26.30.10 dns.noc.local +short          # → 10.26.30.10 (内部ゾーン)
dig @10.26.30.10 example.com +short            # → IP リスト (forwarder)

# === Web UI 疎通 ===
curl -sI http://10.26.30.10:8000/login/ | head -1   # NetBox  HTTP/1.1 200
curl -sI http://10.26.30.10:3000/login   | head -1   # Grafana HTTP/1.1 200
curl -sI http://10.26.30.10:8080/         | head -1   # Shumoku HTTP/1.1 200
curl -sI http://10.26.30.10:9090/         | head -1   # Prometheus HTTP/1.1 302 (→ /graph)

# === Prometheus target 確認 ===
curl -s 'http://10.26.30.10:9090/api/v1/targets?state=any' | jq '.data.activeTargets[] | {job: .labels.job, health: .health}'
# 期待: prometheus / coredns / node すべて up
```

### 9. NetBox 連携の最終設定

NetBox の admin v1 トークンは `ansible/.netbox-admin-token` に自動保存されています:

```bash
cat ansible/.netbox-admin-token
```

ブラウザで <http://10.26.30.10:8080/> (Shumoku) → **Data Sources → + Add → NetBox** で以下を設定:

| 欄 | 値 |
|---|---|
| Name | `netbox-prod` |
| **NetBox URL** | **`http://netbox:8080/`** ← コンテナ内サービス名(`10.26.30.10:8000` ではない) |
| **API token** | `.netbox-admin-token` の中身 |
| Skip TLS verification | チェック不要 |

→ **Save Changes** → **Test Connection** で `Success` 確認。

同様に **Prometheus Data Source** を追加:

| 欄 | 値 |
|---|---|
| Name | `prometheus` |
| Prometheus URL | `http://prometheus:9090/` |

---

## 運用 Runbook

### サービス再起動

```bash
ssh cyokozai@10.26.30.10
sudo docker compose -f /opt/noc/coredns/docker-compose.yaml restart
# プロジェクトディレクトリは /opt/noc/<service>/
```

### ログ確認

```bash
sudo docker logs coredns --tail 100 -f
sudo docker compose -f /opt/noc/netbox-docker/docker-compose.yml logs -f netbox
```

### リソース使用量

```bash
sudo docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

### 設定変更 → 再適用

リポジトリ側の `roles/<service>/templates/*.j2` を編集 → `ansible-playbook deploy-<service>.yml`。

### NetBox の admin パスワード変更

```bash
sudo docker exec -it netbox-docker-netbox-1 /opt/netbox/netbox/manage.py changepassword admin
```

vars.yml 側の `netbox_admin_password` も合わせて更新し、次回デプロイで env から反映。

### Grafana の admin パスワード変更

vars.yml に `grafana_admin_password` を設定 → `ansible-playbook deploy-monitoring.yml`。
(または UI から変更)

### 全サービス停止 / 起動

```bash
for svc in coredns monitoring shumoku netbox-docker; do
  sudo docker compose -f /opt/noc/$svc/docker-compose.yaml down
done
# 起動順は逆: bootstrap (常時) → coredns → netbox → monitoring → shumoku
```

---

## 重要なファイル / パス

| ファイル | 用途 | 注意 |
|---|---|---|
| `ansible/inventory/hosts.yml` | デプロイ先 host | 当日 IP に書き換え |
| `ansible/inventory/group_vars/all/vars.yml` | NW 設計 + パスワード(平文) | 本番では vault.yml に移す |
| `ansible/inventory/group_vars/all/vault.yml.example` | vault テンプレート | `cp → 値埋め → ansible-vault encrypt` |
| `ansible/.netbox-admin-token` | NetBox v1 トークン(自動生成) | gitignored、Shumoku に貼る |
| `ansible/.vault_pass` | vault パスワード | gitignored |

---

## トラブルシューティング

### Q. NetBox に admin / NocAdmin2026! でログインできない
**A.** netbox-docker 4.x はデフォルトで superuser を作らない (`SKIP_SUPERUSER` 既定 true)。
本リポジトリの role は override.yml で `SKIP_SUPERUSER=false` + 環境変数を渡しているが、
既存ボリュームには反映されないことがある。手動作成:

```bash
sudo docker exec netbox-docker-netbox-1 /opt/netbox/netbox/manage.py shell -c "
from django.contrib.auth import get_user_model
User = get_user_model()
u, _ = User.objects.get_or_create(username='admin', defaults={'email': 'admin@example.com'})
u.is_superuser = True; u.is_staff = True
u.set_password('NocAdmin2026!')
u.save()
"
```

### Q. Shumoku → NetBox の Test Connection が 403
**A.** NetBox 4.5+ で **API トークン版 v2 が新規発行のデフォルト**。Shumoku の netbox プラグインは v1 のみ対応(2026/06 時点)。
本リポジトリの role は v1 を自動発行して `.netbox-admin-token` に保存する設計。
NetBox UI から手作りした v2 トークンを使った場合は、`.netbox-admin-token` の値に貼り直すこと。

### Q. CoreDNS が `bind: address already in use` で起動失敗
**A.** systemd-resolved の stub listener が `127.0.0.53:53` を掴んでいる。
roles/coredns が `/etc/systemd/resolved.conf.d/10-disable-stub.conf` を配置して回避する設計。
手動なら:
```bash
echo -e '[Resolve]\nDNSStubListener=no' | sudo tee /etc/systemd/resolved.conf.d/10-disable-stub.conf
sudo systemctl restart systemd-resolved
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
```

### Q. apt update で `E:Conflicting values set for option Signed-By`
**A.** 過去の Docker 入れ直しで `/etc/apt/sources.list.d/docker.list` (legacy) と本リポジトリが置く `docker.sources` (deb822) が両立してしまっている。
common role に cleanup タスク有り(再実行で解消)。手動なら `/etc/apt/sources.list.d/docker.list` と `/etc/apt/keyrings/docker.gpg` を `rm`。

### Q. Prometheus の `node` ターゲットが `down`
**A.** node-exporter が `noc` ネットワークに居ない場合に発生。
roles/monitoring の compose で `node-exporter` を `noc` bridge に attach する設計。
手動確認: `sudo docker inspect node-exporter | grep -A2 Networks`

### Q. ansible-playbook で `apt_repository deprecated` 警告
**A.** ansible-core 2.21 で旧モジュール非推奨化。role は `deb822_repository` に移行済み。
警告のみで実害なし。

### Q. cAdvisor が個別コンテナを検出しない
**A.** Docker 25+ の **containerd-snapshotter モード**(`docker info` で `Storage Driver: overlayfs` と表示)では、cAdvisor が旧形式の `/var/lib/docker/image/<driver>/layerdb/mounts/` を期待して失敗する。root cgroup (`id="/"`) しか見えない。
Phase 1 ではこの理由で cAdvisor を **無効化**している。Phase 2 で:
- `daemon.json` に `"features": {"containerd-snapshotter": false}` を入れて旧ドライバに戻す、または
- 代替の docker-stats-exporter を検証する

---

## 将来計画 — Phase 2 (案 D")

詳細は [`docs/architecture-future.md`](docs/architecture-future.md) を参照。要点:

- **PC1 = Service tier**: CoreDNS + Kea (HA peer) + keepalived
- **PC2 = Monitoring tier**: 同上 + NetBox + Prometheus + Grafana + Shumoku + **Zabbix**
- **VRRP 2-group**(相互スタンバイ)で両 PC active(VIP1 PC1 master / VIP2 PC2 master)
- **Kea HA hook** (hot-standby mode) で DHCP リース自動同期
- **Prometheus active/active**(各 PC 独立 scrape、Grafana 側で 2 datasource)
- **NetBox / Zabbix**: PC2 primary + PC1 cold standby (pg_dump 5分毎 rsync)
- **Zabbix を採用**(NW 機器の SNMP / ICMP); Prometheus はサーバ OS / コンテナ専用に役割分担(被らない)
- **Loki + Promtail** で全コンテナ + systemd journal ログ集約(Grafana で metrics と統合検索)
- **kea-exporter**(Phase 2 で Kea と同時)で DHCP リース数・subnet 使用率を Prometheus に取得

リソース計画: [`docs/resource-planning.md`](docs/resource-planning.md)

### Phase 2 POC — Proxmox VE 上の 2 VM で検証

物理 PC 2 台を本番投入する前に、Proxmox VE 上で sv-noc-01 を **Full Clone** して sv-noc-02 を作り、論理レイヤを検証する。

**クローン手順:**

```
Proxmox web UI:
  sv-noc-01 を右クリック → Clone
    Mode: Full Clone     ← Linked Clone は NG(独立 state 不可)
    Name: sv-noc-02
    Target Storage: 同じ local-lvm
  両 VM の vNIC を同じ vmbr (VLAN 30 bridge) に接続
```

**クローン後の sv-noc-02 で identity リセット (必須):**

```bash
# machine-id (DHCP clientid 衝突防止)
sudo rm /etc/machine-id /var/lib/dbus/machine-id
sudo systemd-machine-id-setup
sudo ln -sf /etc/machine-id /var/lib/dbus/machine-id

# SSH host keys (known_hosts 衝突防止)
sudo rm /etc/ssh/ssh_host_*
sudo dpkg-reconfigure openssh-server

# hostname と IP
sudo hostnamectl set-hostname sv-noc-02
sudo vim /etc/netplan/50-cloud-init.yaml   # IP を 10.1.128.171 等に
sudo netplan apply

# Docker state を空に
sudo systemctl stop docker
sudo rm -rf /var/lib/docker/containers/* /var/lib/docker/volumes/*

sudo reboot
```

**Ansible inventory 拡張:**

```yaml
# ansible/inventory/hosts.yml に追加
pc1_servers:
  hosts:
    sv-noc-01:
      ansible_host: 10.1.128.170
pc2_servers:
  hosts:
    sv-noc-02:
      ansible_host: 10.1.128.171
```

**この POC で検証できる範囲:**

| 検証項目 | 単一物理 PC + 2 VM で再現可能? |
|---|---|
| VRRP 2-group の挙動 | ✅(同じ Linux bridge 上で multicast 透過) |
| Kea HA hook の同期 | ✅(TCP REST) |
| Prometheus active/active | ✅(各 VM 独立 TSDB) |
| pg_dump backup / restore | ✅(VM 間 rsync) |
| 物理 NIC 障害シナリオ | ❌(これだけは物理 2 PC が必要) |
| VLAN tagging 越しの multicast | △(core-sw の SW 設定検証は別途必要) |

### Phase 3 (中長期)

- k3s + helmfile 化 (kube-prometheus-stack, cert-manager, ingress)
- CoreDNS / Kea は DaemonSet (`hostNetwork: true`)
- HPA で NetBox / Grafana の auto-scale

---

## ライセンス / 参考

主要 OSS のライセンス:
- CoreDNS: Apache 2.0
- ISC Kea: MPL 2.0
- NetBox / netbox-docker: Apache 2.0
- Prometheus: Apache 2.0
- Grafana: AGPL-3.0
- Shumoku: AGPL-3.0
- Ansible: GPL-3.0

参考リンク:
- VRRP / FHRP: <https://www.infraexpert.com/study/fhrpz06.html>
- ISC Kea HA: <https://kea.readthedocs.io/en/latest/arm/hooks.html#ha-high-availability>
- netbox-docker: <https://github.com/netbox-community/netbox-docker>
- Shumoku: <https://github.com/konoe-akitoshi/shumoku>
- CoreDNS plugins: <https://coredns.io/plugins/>
