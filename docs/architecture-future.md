# Phase 2 アーキテクチャ — 案 D"

> **適用フェーズ**: 次回イベント向け POC〜本実装
> **検証手段**: Proxmox VE 上に sv-noc-01 (現行 VM) を **Full Clone** → sv-noc-02 として運用
> **本番手段**: 物理 GMKtec PC 2 台

---

## 設計思想

### 1. 影響度別の冗長化

来場者影響系(DNS/DHCP)は **2 ノード相互スタンバイ(VRRP 2-group + Kea HA hook)** で active/active。
監視系の DB-backed サービス(NetBox / Zabbix)は **PC2 primary + PC1 cold standby**(`pg_dump` 5 分毎)で許容 RTO 5-10 分。
DB を持たない監視系(Prometheus / Grafana / Shumoku)は **active/active 配置**(Prometheus は仕組み上自然に独立 scrape)。

### 2. 役割の明確分離

| 層 | サービス | 配置方針 |
|---|---|---|
| 来場者影響系 | CoreDNS / Kea | 両 PC で active(相互スタンバイ) |
| サーバ監視(OS / container) | Prometheus + node-exporter | 各 PC で独立稼働 |
| NW 機器監視 (SNMP / ICMP) | **Zabbix server + DB** | PC2 primary、PC1 cold standby |
| 統合ダッシュボード | Grafana | 各 PC で独立、provisioning 同期 |
| Source of Truth | NetBox + Postgres + Redis | PC2 primary、PC1 cold standby |
| トポロジ可視化 | Shumoku | 各 PC で独立 (data sources は NetBox / Zabbix / Prometheus) |
| L2 冗長制御 | keepalived (VRRP) | 各 PC、host network mode |

---

## 物理 / 論理構成

### 物理配置

```
┌────────────────────────────┐         ┌────────────────────────────┐
│  PC1 (sv-noc-01)           │         │  PC2 (sv-noc-02)           │
│  Ryzen 7640HS / 16GB / 1TB │         │  Ryzen 7640HS / 16GB / 1TB │
│  eth0: 10.26.30.10/24      │◄────────►│  eth0: 10.26.30.11/24      │
│                            │  VLAN30 │                            │
│  ├─ CoreDNS (active)       │         │  ├─ CoreDNS (active)       │
│  ├─ Kea DHCP4 (HA peer)   │         │  ├─ Kea DHCP4 (HA peer)   │
│  ├─ Kea DHCP6 (HA peer)   │◄────TCP─►│  ├─ Kea DHCP6 (HA peer)   │
│  ├─ keepalived             │  VRRP   │  ├─ keepalived             │
│  ├─ Prometheus (independ.)│         │  ├─ Prometheus (independ.)│
│  ├─ node-exporter          │         │  ├─ node-exporter          │
│  ├─ Grafana                │         │  ├─ Grafana                │
│  ├─ Shumoku                │         │  ├─ Shumoku                │
│  └─ (cold) NetBox/PG       │◄──rsync─│  ├─ NetBox + Postgres      │
│      Zabbix/PG             │  dump   │  ├─ Zabbix server + PG     │
└────────────────────────────┘         │  └─ /opt/noc/backups       │
                                       └────────────────────────────┘
        ▲                                       ▲
        │ VIP1: 10.26.30.20 (G1 master)         │
        │ VIP2: 10.26.30.21 (G2 master)         │
        ▼                                       ▼
    [ クライアント DHCP option 6: DNS = 10.26.30.20, 10.26.30.21 ]
```

### IP / VLAN

| 種別 | IP | 説明 |
|---|---|---|
| PC1 static | 10.26.30.10 | mgmt + サービス bind |
| PC2 static | 10.26.30.11 | mgmt + サービス bind |
| VRRP VIP1 (Group 1) | 10.26.30.20 | PC1 が普段 master、DHCP/DNS 受付 |
| VRRP VIP2 (Group 2) | 10.26.30.21 | PC2 が普段 master、DHCP/DNS 受付 |
| Web UI | PC1/PC2 直 IP | NetBox/Grafana/Shumoku/Zabbix の管理 UI は VIP 介さない |

---

## コンポーネント設計

### A. CoreDNS — active/active

**両 PC で同じ zone / forwarder を提供**。VRRP 不要。

クライアントの `/etc/resolv.conf` には DHCP option 6 経由で `[10.26.30.20, 10.26.30.21]` (両 VIP) が入る。
クライアント resolver が **両方を試す**ので自然フェイルオーバ。

`internal_zone` の zone ファイルは Ansible で両 PC に配布 → 内容は完全に同じ。
forwarder (1.1.1.1, 8.8.8.8) も同一。

### B. Kea DHCP — HA hook (hot-standby mode)

ISC Kea の公式 **High Availability hook library** を使う。

```jsonc
{
  "Dhcp4": {
    "hooks-libraries": [
      {
        "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_ha.so",
        "parameters": {
          "high-availability": [{
            "this-server-name": "kea-pc1",
            "mode": "hot-standby",
            "heartbeat-delay": 10000,
            "max-response-delay": 60000,
            "max-ack-delay": 10000,
            "peers": [
              {"name": "kea-pc1", "url": "http://10.26.30.10:8000/", "role": "primary",        "auto-failover": true},
              {"name": "kea-pc2", "url": "http://10.26.30.11:8000/", "role": "standby",        "auto-failover": true}
            ]
          }]
        }
      }
    ],
    "control-sockets": { "socket-type": "unix", "socket-name": "/run/kea/kea4-ctrl-socket" }
  }
}
```

- `mode: hot-standby` → PC1 が active、PC2 はリースを継承し続けて待機
- `auto-failover: true` → 5 秒以上 heartbeat 不在で PC2 が昇格
- 切替後 PC1 復旧時は元に戻る(`primary` 役割優先)
- リース DB は memfile で各々持ち、HA hook が REST API 経由で同期

別パターン: `mode: load-balancing`(両方 active、ハッシュで割当分割)も選べる。プール枯渇リスク考えるとイベント NOC では hot-standby 推奨。

### C. keepalived — VRRP 2-group(相互スタンバイ)

両 PC で `keepalived` を host network mode のコンテナ(or systemd unit)として動かす。

**PC1 の keepalived.conf:**
```conf
vrrp_script chk_kea {
    script "/usr/bin/pgrep keactrl"
    interval 2
    fall 2
    rise 2
    weight -50
}

# Group 1: PC1 が常時 master
vrrp_instance VI_G1 {
    state MASTER
    interface eth0
    virtual_router_id 30
    priority 200
    advert_int 1
    authentication { auth_type PASS  auth_pass NocVip2026 }
    virtual_ipaddress { 10.26.30.20/24 dev eth0 }
    track_script { chk_kea }
}

# Group 2: PC1 は backup (PC2 master の予備)
vrrp_instance VI_G2 {
    state BACKUP
    interface eth0
    virtual_router_id 31
    priority 100
    advert_int 1
    authentication { auth_type PASS  auth_pass NocVip2026 }
    virtual_ipaddress { 10.26.30.21/24 dev eth0 }
}
```

PC2 は priority を反転(G1 = 100 backup / G2 = 200 master)。

**Docker compose 起動の場合:**
```yaml
services:
  keepalived:
    image: osixia/keepalived:2.0.20
    container_name: keepalived
    restart: unless-stopped
    network_mode: host       # ← 必須(L2 multicast 224.0.0.18)
    cap_add: [NET_ADMIN, NET_BROADCAST, NET_RAW]
    volumes:
      - ./keepalived.conf:/usr/local/etc/keepalived/keepalived.conf:ro
```

### D. Prometheus — active/active 独立 scrape

両 PC で完全に独立 Prometheus を稼働。両方が同じ target を scrape し、各々が自前の TSDB を持つ。

#### scrape 対象(Phase 2 目標)

| ジョブ | エクスポータ | メトリクス | デプロイ場所 |
|---|---|---|---|
| **prometheus** | (self) | scrape 状態、TSDB 容量、active series 数 | 各 PC |
| **node** | node-exporter | OS CPU/メモリ/ディスク/NW | 各 PC |
| **coredns** | CoreDNS 組込 (`:9153/metrics`) | クエリ数、応答時間、cache ヒット率、forward エラー | 各 PC |
| **kea** | [`kea-exporter`](https://github.com/mweinelt/kea-exporter) (Python) | DHCP リース数、subnet 使用率、ack/nak 数 | 各 PC |
| **container** | **cAdvisor** または **代替** ※ | コンテナ単位 CPU/mem/NW | 各 PC |
| **blackbox** | blackbox_exporter | 外形 ICMP / HTTP / TCP プローブ | PC2 集約 |
| **postgres** | postgres_exporter | NetBox/Zabbix DB のクエリ性能、コネクション数 | PC2 |

※ **cAdvisor 互換性問題**: Docker 25+ の containerd-snapshotter モード(`storage driver: overlayfs`)では cAdvisor が個別コンテナを列挙できない既知の問題あり。Phase 2 では以下のいずれか:
- (a) `/etc/docker/daemon.json` で `"features": {"containerd-snapshotter": false}` に設定して旧 `overlay2` ドライバに戻す(VM 再構築相当の影響)
- (b) Docker daemon 内蔵 `/metrics` エンドポイント(`metrics-addr` 設定)で engine-level のみ取得し、コンテナ単位は諦める
- (c) 代替エクスポータ([`stevegreenstreet/docker_stats_exporter`](https://github.com/StevenG-Mod/docker_stats_exporter) 等)を検証
- (d) cAdvisor 上流の修正待ち

**Grafana 側で 2 datasource として登録:**

**Grafana 側で 2 datasource として登録:**

```yaml
# roles/monitoring/templates/grafana-datasource.yaml.j2
apiVersion: 1
datasources:
  - name: Prometheus-PC1
    type: prometheus
    url: http://10.26.30.10:9090
  - name: Prometheus-PC2
    type: prometheus
    url: http://10.26.30.11:9090
```

ダッシュボードはどちらの datasource を選ぶか変数化(`$datasource`)。片方落ちたら手動で他方に切替、または UI 上の Cluster mode で merge。

将来的に Thanos / Mimir で global query する選択肢もある(本イベントでは過剰)。

### E. Grafana — 各 PC 独立 / provisioning で同期

各 PC の Grafana は SQLite 個別保持。dashboard / alert rule は Ansible の `roles/monitoring/templates/` に YAML で配置し、`provisioning/dashboards/` 経由で両 PC に同じ内容を配布。

ユーザ管理は最小限(admin だけ)、共有アクセスは LDAP / OAuth は導入しない。
alert state(現在進行中のアラート)は同期しないが、両方で発火するだけなので問題なし(重複通知に注意)。

### F. NetBox + Postgres + Redis — PC2 primary / PC1 cold standby

- PC2 で常時稼働(現行 Phase 1 と同じ)
- 5 分ごとに `pg_dump` を `/opt/noc/backups/netbox-<timestamp>.sql.gz` に出力
- PC2 → PC1 へ `rsync` (sshd 経由)
- PC1 では NetBox スタックを **停止状態で配置**(compose は存在するが down)

**復旧手順 (PC2 死亡時):**
```bash
# PC1 上で:
cd /opt/noc/netbox-docker
docker compose up -d postgres redis redis-cache
# postgres が ready になるまで待つ
docker exec -i netbox-docker-postgres-1 psql -U netbox netbox < /opt/noc/backups/netbox-latest.sql
docker compose up -d
# DNS の netbox.noc.local A レコードを 10.26.30.10 に切替
```

RTO 目標: 5-10 分。RPO: 最大 5 分(dump 間隔)。

### G. Zabbix server + Postgres — PC2 primary / PC1 cold standby

NetBox と同じ DR パターン。

`zabbix-server` + `zabbix-web` + `zabbix-postgres` を PC2 に配置。
SNMP / ICMP discovery で NW 機器を自動取り込み、テンプレート(`Template Net Generic SNMPv2`, `Template Module ICMP Ping` 等)を機器に適用。

アラート発火先(media type):
- Slack(NOC オペレータチャンネル)
- メール(オペレータ宛)
- (任意) PagerDuty / OnCall

### H. Loki + Promtail — ログ集約

メトリクスでは捉えられない **「何が起きたか」** の情報源。会場 NOC の事後分析・トラブルシュートで決定的に役立つ。

#### 構成

```
[各 PC]
  ├─ Promtail (sidecar): /var/lib/docker/containers/*/*-json.log を tail
  │    └─ systemd journal も読む(host OS のログ)
  │
  │     ↓ HTTP push (gzip 圧縮、~10s ごと)
  │
  [PC2]
  └─ Loki (single binary, filesystem backend)
       /var/lib/loki/chunks に永続化
       保持期間: 14 日(retention)
```

#### 取得対象

| ソース | 内容 |
|---|---|
| Docker container logs (両 PC) | 全コンテナの stdout/stderr |
| systemd journal (両 PC) | sshd, kernel, NetworkManager, docker daemon |
| (任意) syslog 受信 | VyOS / FS SW からの syslog forward 先 |

#### Grafana での使い方

```logql
# 「18:30 ごろ DNS の応答が遅かった」を調査
{container="coredns"} |= "WARN"
  | logfmt
  | __timestamp__ > 1735563000 and __timestamp__ < 1735563600

# Kea のエラー集計(時系列)
count_over_time({container="kea-dhcp4"} |= "ERROR" [5m])

# 来場者 DHCP の DISCOVER 数を時系列で
count_over_time({container="kea-dhcp4"} |= "DHCPDISCOVER" [1m])
```

#### Phase 2 の HA 戦略

- **Loki single instance** (PC2 のみ)
- chunks ディレクトリを `rsync` で PC1 backup
- PC2 障害時の RTO: 5-10 分(chunks 復元 + Loki 起動)
- 真の HA が必要なら **MinIO + Loki multi-node** に移行(Phase 3)

#### リソース見積

| サービス | RAM | CPU | ディスク |
|---|---|---|---|
| Loki (PC2) | 200 MB - 1 GB | 0.5-1 vCPU | 1 GB/日(粗推定) |
| Promtail (各 PC) | 50-100 MB | 0.1 vCPU | わずか |

### I. Shumoku — 各 PC 独立 / data sources は Ansible で同期

両 PC で Shumoku を稼働。data source 登録は Ansible で API 経由 POST する(現状は UI 手動だが、Phase 2 で自動化):

- Data source 1: **NetBox** (`http://netbox:8080/` + v1 API token)
- Data source 2: **Prometheus** (`http://prometheus:9090/` — 自分の PC のもの)
- Data source 3: **Zabbix** (`http://zabbix-web:8080/api_jsonrpc.php` + zabbix admin token)

SQLite (`/data/shumoku.db`) は各 PC で個別保持。設定はすべて Ansible 経由なので、再生成しても同一の状態が復元できる。

---

## 障害シナリオ別の動作

### Case 1: PC1 完全停止

| 影響範囲 | 状態 |
|---|---|
| DNS (VIP1 → PC1) | VRRP G1 が PC2 に昇格、VIP1 = PC2 が応答開始(切替 3-5 秒) |
| DHCP | 同上、Kea HA hook で seamless 切替 |
| Prometheus | PC2 側で継続 scrape、PC1 期間の OS metrics は欠落 |
| Grafana | PC2 の Grafana で全表示継続 |
| NetBox / Zabbix | PC2 で継続稼働(無影響) |
| 来場者影響 | **なし** |

### Case 2: PC2 完全停止

| 影響範囲 | 状態 |
|---|---|
| DNS (VIP2 → PC2) | VRRP G2 が PC1 に昇格、VIP2 = PC1 が応答開始 |
| DHCP | Kea HA で PC1 が単独動作モードに切替 |
| Prometheus | PC1 で継続、PC2 metrics 欠落 |
| Grafana | PC1 の Grafana で表示継続 |
| NetBox | **5-10 分停止** → PC1 で cold standby 起動 → 復旧 |
| Zabbix | **5-10 分停止** → 同上 |
| 来場者影響 | **なし**(DNS/DHCP は PC1 で継続) |

### Case 3: ネットワーク分断(両 PC は生存だが互いに疎通不能)

split-brain リスク:
- VRRP: 両 PC が「自分が master」と判断 → 両 VIP が両方で active になり ARP 衝突
- Kea HA: heartbeat ロスで両方 primary 化、リース重複

軽減策:
- VyOS 等の上流デバイスから両 PC への ICMP を `vrrp_script` で監視し、上流死活と連動して priority を下げる
- Kea HA hook の `max-response-delay` を長めに設定(瞬断で誤検知しない)

完全解消は **3 ノード合意(etcd 等)** が必要。当面は許容するか、運用ルールでカバー。

---

## デプロイ POC ロードマップ(Proxmox VE 上の 2 VM)

### Step 1. クローン VM 作成

```
Proxmox web UI:
  sv-noc-01 (VM 183) を右クリック → Clone
    Mode: Full Clone (Linked Clone NG)
    Name: sv-noc-02
    Target Storage: 同じ local-lvm
  クローン完了後、両 VM の vNIC を同じ vmbr1128 に接続
```

### Step 2. クローン VM の identity リセット

```bash
ssh cyokozai@10.1.128.171   # 仮 IP

# machine-id
sudo rm /etc/machine-id /var/lib/dbus/machine-id
sudo systemd-machine-id-setup
sudo ln -sf /etc/machine-id /var/lib/dbus/machine-id

# SSH host keys
sudo rm /etc/ssh/ssh_host_*
sudo dpkg-reconfigure openssh-server

# hostname
sudo hostnamectl set-hostname sv-noc-02

# Docker state を空に
sudo systemctl stop docker
sudo rm -rf /var/lib/docker/containers/* /var/lib/docker/volumes/*

sudo reboot
```

### Step 3. Ansible inventory 拡張

```yaml
# ansible/inventory/hosts.yml
all:
  children:
    pc1_servers:
      hosts:
        sv-noc-01:
          ansible_host: 10.1.128.170
    pc2_servers:
      hosts:
        sv-noc-02:
          ansible_host: 10.1.128.171
    dns_servers:           { hosts: { sv-noc-01: {}, sv-noc-02: {} } }
    dhcp_servers:          { hosts: { sv-noc-01: {}, sv-noc-02: {} } }
    keepalived_servers:    { hosts: { sv-noc-01: {}, sv-noc-02: {} } }
    prometheus_servers:    { hosts: { sv-noc-01: {}, sv-noc-02: {} } }
    grafana_servers:       { hosts: { sv-noc-01: {}, sv-noc-02: {} } }
    shumoku_servers:       { hosts: { sv-noc-01: {}, sv-noc-02: {} } }
    netbox_primary:        { hosts: { sv-noc-02: {} } }
    netbox_standby:        { hosts: { sv-noc-01: {} } }
    zabbix_primary:        { hosts: { sv-noc-02: {} } }
    zabbix_standby:        { hosts: { sv-noc-01: {} } }
```

### Step 4. 役割追加(優先順)

1. **keepalived role**(VRRP 2-group config)
2. **Kea role の再生**(HA hook 付き)
3. **Prometheus role 改修**(両 PC で稼働、Grafana datasource を 2 つに)
4. **NetBox role 改修**(`netbox_role` で primary / standby を分岐、cold 側は `state: stopped`)
5. **新規 backup role**(`pg_dump` + `rsync` の cron 配布)
6. **Zabbix role 新規**(server / web / agent の 3 サービス)

### Step 5. 検証項目

- [ ] VIP1 が PC1 で active、VIP2 が PC2 で active
- [ ] `ip -4 addr show eth0` で VIP が見える
- [ ] `dig @10.26.30.20 dns.noc.local` と `dig @10.26.30.21 dns.noc.local` 両方応答
- [ ] PC1 の Kea を停止 → 5 秒以内に PC2 が HA hook で primary 昇格
- [ ] Grafana で 2 つの Prometheus datasource が見える
- [ ] PC2 を `shutdown -h now` → VIP2 が PC1 に移る、NetBox は停止する
- [ ] PC1 で cold standby NetBox を起動 → `pg_dump` リストア → API 応答

---

## Phase 3 への展望(参考)

Phase 2 が安定したら、次の改善:

| 改善 | 効果 |
|---|---|
| **3 ノード化** | etcd quorum で split-brain 完全解消 |
| **k3s + helmfile** | autoscaling、Pod 自己回復、宣言型運用 |
| **kube-prometheus-stack** | Prometheus / Grafana / Alertmanager 一括導入 |
| **Patroni** | NetBox / Zabbix の PG 真の HA |
| **MinIO** | Loki のログ集約、PG dump 配置先 |
| **NixOS bootstrap** | OS インストール作業ゼロ化 |

---

## 参考リンク

- [keepalived 公式](https://www.keepalived.org/)
- [Kea HA hook documentation](https://kea.readthedocs.io/en/latest/arm/hooks.html#ha-high-availability)
- [Prometheus federation / remote_write](https://prometheus.io/docs/prometheus/latest/federation/)
- [Zabbix SNMP monitoring](https://www.zabbix.com/documentation/current/en/manual/config/items/itemtypes/snmp)
- [VRRP / FHRP 解説 (Infraexpert)](https://www.infraexpert.com/study/fhrpz06.html)
- [Patroni (Postgres HA)](https://github.com/zalando/patroni)
