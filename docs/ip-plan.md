# NOC IP / VLAN 計画(本番)

> **適用**: Iwasaki Shizuoka 会場 NOC
> **策定日**: 2026-06-16
> **担当**: Server チーム
> **連携先**: L2L3 (BB) チーム, NW チーム

---

## サマリ(BB チーム向け確認事項)

```
サーバ実 IP (Server チームが管理):
  PC01 mgmt:    10.26.10.11/24  (VLAN 10)
  PC01 service: 10.26.30.10/24  (VLAN 30)
  PC02 mgmt:    10.26.10.12/24  (VLAN 10)
  PC02 service: 10.26.30.11/24  (VLAN 30)

サービス VIP (VRRP, 来場者・他チームに見せる IP):
  DNS/DHCP プライマリ:   10.26.30.20  (VRRP G1, 普段 PC01 master)
  DNS/DHCP セカンダリ:   10.26.30.21  (VRRP G2, 普段 PC02 master)

DHCP 提供範囲:
  VLAN 20 (customer) のみ提供 → クライアントに自動配布
  VLAN 10 / VLAN 30 は static オンリー(プール無し)
```

---

## IP 設計方針

### 設計思想
- **連番予約方式**(案 X'): 各 VLAN 内で用途別の連番ブロックを予約
- `.1` = SVI / Gateway, `.2-.9` = NW 機器予約, `.10-.19` = サーバ, `.20-.29` = VRRP VIP, `.30-.99` = 将来サービス, `.100-.254` = DHCP プール(VLAN 20 のみ使用)
- **拡張性**: PC 03, 04 を増設するときは `.13`, `.14` に並べる。VIP 増設も `.22` 以降に並べる
- **DHCP 提供範囲を明確化**: クライアントが自動取得するのは customer (VLAN 20) のみ。サーバ / NW 機器は固定 IP

### VLAN 構成(再掲)

| VLAN | 名前 | IPv4 Prefix | IPv6 Prefix | Gateway | DHCP 提供 | 想定台数 |
|---|---|---|---|---|---|---|
| 10 | management | 10.26.10.0/24 | 2001:0d90:10::/64 | 10.26.10.1 | **無し**(static のみ) | 254 |
| 20 | customer | 10.26.20.0/22 | 2001:0d90:20::/64 | 10.26.20.1 | **あり**(全範囲) | 1024 |
| 30 | server | 10.26.30.0/24 | 2001:0d90:30::/64 | 10.26.30.1 | **無し**(static のみ) | 254 |

---

## VLAN 10 (management) — static のみ

| IP | 用途 | 割当先 | 担当 |
|---|---|---|---|
| 10.26.10.1 | GW SVI10 | L3 SW | BB |
| 10.26.10.2 | core-sw mgmt | core-sw | BB |
| 10.26.10.3 | hall-sw mgmt | hall-sw | BB |
| 10.26.10.4 | noc-sw mgmt | noc-sw | BB |
| 10.26.10.5-.10 | 予約(NW 機器追加) | — | BB |
| **10.26.10.11** | **PC01 mgmt (eth0)** | sv-noc-01 | **Server** |
| **10.26.10.12** | **PC02 mgmt (eth0)** | sv-noc-02 | **Server** |
| 10.26.10.13-.19 | 予約(サーバ追加) | — | Server |
| 10.26.10.20-.29 | 予約(管理用 VIP) | — | — |
| 10.26.10.30-.99 | 予約(NW 機器・サーバ追加) | — | — |
| 10.26.10.100-.254 | 予約(将来 admin 用 DHCP プールにするなら) | — | — |

### 用途
- **NW 機器・サーバの管理(SSH / Ansible / monitoring SNMP)**
- 来場者は到達不可(L3 ACL で deny)

---

## VLAN 20 (customer) — DHCP 提供

| IP | 用途 | 割当先 | 担当 |
|---|---|---|---|
| 10.26.20.1 | GW SVI20 | L3 SW | BB |
| 10.26.20.2-.9 | 予約(L3 機器・DHCP relay 関連) | — | BB |
| **10.26.20.10 〜 10.26.23.254** | **DHCP プール(動的払い出し)** | Kea が払い出し | **Server** |
| 10.26.23.255 | broadcast | — | — |

### DHCP 設定
- **DHCP サーバ**: VIP1 (10.26.30.20) primary, VIP2 (10.26.30.21) secondary
- **DHCP relay 必要**: L3 SW の VLAN 20 SVI に下記設定
  ```
  interface vlan 20
    ip helper-address 10.26.30.20
    ip helper-address 10.26.30.21
  ```
- **配布する option**:
  - option 1 (subnet mask): `255.255.252.0`(/22)
  - option 3 (router): `10.26.20.1`
  - option 6 (DNS): `10.26.30.20, 10.26.30.21`
  - option 51 (lease time): 14400 秒(4 時間)
  - option 15 (domain name): `noc.local`

### 用途
- 来場者の Wi-Fi 接続(Meraki AP 経由)
- DHCP 取得後、上記 DNS から名前解決

---

## VLAN 30 (server) — static のみ

| IP | 用途 | 割当先 | 担当 |
|---|---|---|---|
| 10.26.30.1 | GW SVI30 | L3 SW | BB |
| 10.26.30.2-.9 | 予約(L3 機器) | — | BB |
| **10.26.30.10** | **PC01 service (eth1)** | sv-noc-01 | **Server** |
| **10.26.30.11** | **PC02 service (eth1)** | sv-noc-02 | **Server** |
| 10.26.30.12-.19 | 予約(サーバ追加) | — | Server |
| **10.26.30.20** | **VRRP VIP1 (DNS/DHCP primary)** | 普段 PC01 master | **Server** |
| **10.26.30.21** | **VRRP VIP2 (DNS/DHCP secondary)** | 普段 PC02 master | **Server** |
| 10.26.30.22-.29 | 予約(VIP 追加用) | — | Server |
| 10.26.30.30-.99 | 予約(将来サービス) | — | Server |
| 10.26.30.100-.254 | 予約(static 拡張、DHCP プール撤廃) | — | — |

### 用途
- DNS / DHCP サービス bind
- 監視 stack(Prometheus / Grafana / Loki / Zabbix)
- NetBox / Shumoku
- 来場者は到達不可だが、DNS/DHCP の VIP は L3 で routing 許可

---

## BB チーム宛の依頼事項

### A. SVI 設定

```
interface vlan 10
  description management
  ip address 10.26.10.1/24
  ipv6 address 2001:0d90:10::1/64

interface vlan 20
  description customer
  ip address 10.26.20.1/22       # /22 注意
  ipv6 address 2001:0d90:20::1/64
  ip helper-address 10.26.30.20  # DHCP relay primary
  ip helper-address 10.26.30.21  # DHCP relay secondary

interface vlan 30
  description server
  ip address 10.26.30.1/24
  ipv6 address 2001:0d90:30::1/64
```

### B. inter-VLAN routing / ACL

| from | to | port/proto | 用途 | 許可 |
|---|---|---|---|---|
| 20 (customer) | 30 (server) | 53/udp, 53/tcp | DNS | ✅ |
| 20 (customer) | 30 (server) | ICMP echo | 疎通確認 | ✅ |
| 20 (customer) | 30 (server) | その他 | — | ❌ |
| 20 (customer) | 10 (mgmt) | * | — | ❌ |
| 10 (mgmt) | 30 (server) | 22/tcp (SSH), HTTP UI 等 | NOC オペレータの管理アクセス | ✅ |
| 10 (mgmt) | 20 (customer) | * | — | ❌ (admin が必要時のみ許可) |
| 30 (server) | * | * | egress(forwarder DNS, npm 等) | ✅ |

### C. スイッチポート割当(core-sw / noc-sw)

| ポート | VLAN | tagged/untagged | 接続先 |
|---|---|---|---|
| 例: noc-sw Gi1/0/1 | 10 | untagged | PC01 NIC1 (mgmt, eth0) |
| 例: noc-sw Gi1/0/2 | 30 | untagged | PC01 NIC2 (service, eth1) |
| 例: noc-sw Gi1/0/3 | 10 | untagged | PC02 NIC1 (mgmt, eth0) |
| 例: noc-sw Gi1/0/4 | 30 | untagged | PC02 NIC2 (service, eth1) |

→ ポート番号は実機割当に合わせて BB チームで決定。

### D. VRRP multicast の通過

- VLAN 30 内で **multicast 224.0.0.18 (VRRP)** が PC01 ↔ PC02 間で通る必要あり
- 通常 L2 SW は multicast 透過(IGMP snooping 切らなくて良い、VRRP は IGMP に乗らない)
- 確認: VLAN 30 SVI に multicast 関係の ACL がないこと

---

## クライアント DHCP 取得フロー(参考)

```
[来場者 PC]                                  [L3 SW]                [DNS/DHCP]
  │                                            │                         │
  ├ DHCPDISCOVER (broadcast, VLAN 20)         ─┤                         │
  │                                            ├─ relay: unicast to VIP1 ┤
  │                                            │                         │
  │                                       (Kea が IP 確定)              │
  │                                            │                         │
  ├ DHCPOFFER (10.26.20.123, GW=.20.1,        ←┤                         │
  │   DNS=.30.20+.30.21, lease=4h)            │                         │
  │                                            │                         │
  ├ DHCPREQUEST + DHCPACK                      │                         │
  │                                            │                         │
  └ 名前解決:                                                              │
     "www.google.com" を DNS .30.20 へ問い合わせ ─→ CoreDNS が forward
```

---

## 変更履歴

| 日付 | 変更 | 担当 |
|---|---|---|
| 2026-06-16 | 初版作成、案 X' で確定 | Server |
