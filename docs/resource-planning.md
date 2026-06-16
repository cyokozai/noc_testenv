# リソース計画

> Docker compose `deploy.resources` で各サービスに `limits` (cgroup 強制) と `reservations` (Swarm 用 / 標準 compose では informational) を設定する際の計画値。
> standalone compose では **`limits` のみ enforce** される点に注意。

---

## ハードウェア前提

| 項目 | PC1 / PC2 共通 |
|---|---|
| CPU | Ryzen 7640HS (6 cores / 12 threads) |
| RAM | 16 GB DDR5 |
| Storage | 1 TB NVMe |
| NIC | dual 2.5GbE |

### OS / Docker 留保

| 用途 | 留保量 |
|---|---|
| Ubuntu 24.04 idle (kernel, journald, sshd, chrony) | 0.5-1.0 GB / 0.3 vCPU |
| Docker engine + containerd + buildkit | 0.2-0.5 GB / 0.2 vCPU |
| バーストキャッシュ余白 | 0.5 GB |
| **合計留保** | **約 2 GB / 約 1 vCPU** |

### コンテナに振れる枠

| | CPU | Memory |
|---|---|---|
| 物理 | 12 vCPU | 16 GB |
| 留保後 | **〜11 vCPU** | **〜14 GB** |

---

## PC1 — Service tier

### 稼働サービス (Phase 2)

- CoreDNS
- Kea DHCP4 / DHCP6 (HA peer)
- Kea Control Agent (REST API for HA)
- keepalived

加えて Phase 2 で active/active になるもの:
- Prometheus + node-exporter
- Grafana
- Shumoku

加えて cold standby (停止状態で配置、PC2 死亡時のみ起動):
- NetBox + Postgres + Redis x2 + workers
- Zabbix server + DB

### リソース配分表 (PC1, 平常時)

| サービス | limits CPU | limits Memory | reservations CPU | reservations Memory | 根拠 |
|---|---|---|---|---|---|
| CoreDNS | 1.0 | 256M | 0.1 | 64M | 1500 qps / 1 core 余裕 |
| Kea DHCP4 | 1.0 | 384M | 0.1 | 128M | 来場時バーストでメモリ膨らむ |
| Kea DHCP6 | 1.0 | 256M | 0.1 | 64M | DHCP4 より軽い |
| Kea Control Agent | 0.3 | 128M | 0.05 | 32M | REST API のみ |
| keepalived | 0.2 | 64M | 0.05 | 32M | tiny daemon |
| Prometheus | 2.0 | 2 G | 0.5 | 1 G | TSDB クエリで burst |
| node-exporter | 0.2 | 128M | 0.05 | 32M | tiny |
| Grafana | 1.0 | 1 G | 0.2 | 256M | UI rendering |
| Shumoku | 1.0 | 512M | 0.2 | 256M | NetBox/Zabbix sync で CPU |
| **小計 (active)** | **7.7** | **~4.7 GB** | **1.45** | **~1.9 GB** | |
| NetBox web (cold) | 2.0 | 2 G | — | — | 停止中はゼロ消費、起動時のみ |
| NetBox worker (cold) | 1.0 | 1 G | — | — | 同上 |
| Postgres-NetBox (cold) | 2.0 | 2 G | — | — | 同上 |
| Redis x2 (cold) | 1.0 | 512M | — | — | 同上 |
| Zabbix-server (cold) | 1.0 | 1 G | — | — | 同上 |
| Zabbix-DB (cold) | 1.0 | 1 G | — | — | 同上 |
| **小計 (cold standby)** | (7.0) | (7.5 GB) | — | — | 起動時のみカウント |

### PC1 物理に対する平常時使用率

| | CPU | Memory |
|---|---|---|
| limits 合計 (active のみ) | 7.7 / 11 vCPU (**70%**) | 4.7 / 14 GB (**34%**) |
| reservations 合計 | 1.45 / 11 vCPU (**13%**) | 1.9 / 14 GB (**14%**) |

PC2 死亡時に cold standby 全部起動した場合:
| | CPU | Memory |
|---|---|---|
| limits 合計 (active + cold 起動) | 14.7 / 11 vCPU (**134% overcommit**) | 12.2 / 14 GB (**87%**) |

CPU overcommit は時間共有で吸収可能(全 burst しないので)。
Memory は **87% でかなりギリギリ**。OOM 回避のため監視必須、限度を超えそうなら Zabbix を縮退 mode で起動する判断を運用ルールに含める。

---

## PC2 — Monitoring tier (Phase 2 平常時)

### 稼働サービス

- CoreDNS
- Kea DHCP4 / DHCP6 / CA (HA peer)
- keepalived
- Prometheus + node-exporter
- Grafana
- Shumoku
- **NetBox primary** (+ Postgres + Redis x2 + workers)
- **Zabbix server primary** (+ DB)
- (将来) Loki

### リソース配分表 (PC2)

| サービス | limits CPU | limits Memory | reservations CPU | reservations Memory | 根拠 |
|---|---|---|---|---|---|
| CoreDNS | 1.0 | 256M | 0.1 | 64M | PC1 と同じ |
| Kea DHCP4 (HA peer) | 1.0 | 512M | 0.2 | 256M | HA 同期分メモリ多め |
| Kea DHCP6 (HA peer) | 1.0 | 384M | 0.1 | 128M | |
| Kea Control Agent | 0.3 | 128M | 0.05 | 32M | |
| keepalived | 0.2 | 64M | 0.05 | 32M | |
| **NetBox web** | 2.0 | 2 G | 0.5 | 1 G | gunicorn 5 worker |
| NetBox worker | 1.0 | 1 G | 0.2 | 512M | RQ worker |
| NetBox housekeeping | 0.3 | 256M | 0.05 | 64M | 定期 cleanup |
| **Postgres (NetBox)** | 2.0 | 2 G | 0.5 | 512M | クエリ burst 想定 |
| Redis | 0.5 | 256M | 0.1 | 64M | NetBox cache |
| Redis-cache | 0.5 | 256M | 0.1 | 64M | NetBox cache 2 |
| **Prometheus** | 2.0 | 2 G | 0.5 | 1 G | scrape + query 両方 |
| node-exporter | 0.2 | 128M | 0.05 | 32M | |
| **Grafana** | 1.0 | 1 G | 0.2 | 256M | UI rendering |
| **Shumoku** | 1.0 | 512M | 0.2 | 256M | sync 時 CPU |
| **Zabbix server** | 1.0 | 1 G | 0.3 | 512M | SNMP poll, 内部 trigger |
| **Zabbix web** | 0.5 | 512M | 0.1 | 128M | PHP-FPM + nginx |
| **Postgres (Zabbix)** | 1.0 | 1 G | 0.3 | 512M | 履歴データ蓄積 |
| **Loki** | 1.0 | 1 G | 0.2 | 512M | ログ取り込み(両 PC の container/journal を集約) |
| **Promtail (PC2 内)** | 0.2 | 128M | 0.05 | 32M | tail + push のみ |
| **合計** | **18.7** | **~14.4 GB** | **4.1** | **~6.5 GB** | |

### PC2 物理に対する使用率

| | CPU | Memory |
|---|---|---|
| limits 合計 | 18.7 / 11 vCPU (**170% overcommit**) | 14.4 / 14 GB (**103% — 物理超え**) |
| reservations 合計 | 4.1 / 11 vCPU (**37%**) | 6.5 / 14 GB (**46%**) |

CPU は overcommit OK(時間共有)。
**Memory が 103% で物理超え**。Loki を入れる場合は他サービスを圧縮する必要あり:
- Prometheus retention を 15d → 7d(`--storage.tsdb.retention.time=7d`)で削減効果大
- Postgres の `shared_buffers` を 256MB に制限
- Loki retention を 14d → 7d
- NetBox worker / housekeeping は idle 時にメモリを返すよう Python GC を tune
- それでもダメなら **Zabbix の history retention 短縮** or **Loki は MinIO 経由で外部 storage に**

#### PC1 への Loki 分散も検討

Phase 2 で Loki を **PC1 に置く**選択肢もあり(PC2 が DB heavy なので)。
PC1 の余裕(memory 34% 使用、cold standby 込みでも 87%)を考えるとアリ:

```
PC1:
  - active 群 + Loki (PC2 の DB 圧迫を避ける)
  - cold standby NetBox/Zabbix

PC2:
  - active 群 + NetBox primary + Zabbix primary
  - Promtail で PC1 の Loki へ push
```

この場合 PC1 リソースに `Loki +1 GB` を追加、PC2 から Loki を抜く。

#### Promtail は各 PC 必須

Loki が片寄せの場合も、Promtail は各 PC に DaemonSet 的に配置(各 PC のローカルログを集めて Loki へ push)。

---

## limits / reservations の Ansible 変数化

`group_vars/all/vars.yml` に集約:

```yaml
resources:
  coredns:
    limits:       { cpu: '1.0', memory: 256M }
    reservations: { cpu: '0.1', memory: 64M }
  kea_dhcp4:
    limits:       { cpu: '1.0', memory: 384M }
    reservations: { cpu: '0.1', memory: 128M }
  kea_dhcp6:
    limits:       { cpu: '1.0', memory: 256M }
    reservations: { cpu: '0.1', memory: 64M }
  kea_ca:
    limits:       { cpu: '0.3', memory: 128M }
    reservations: { cpu: '0.05', memory: 32M }
  keepalived:
    limits:       { cpu: '0.2', memory: 64M }
    reservations: { cpu: '0.05', memory: 32M }
  netbox:
    limits:       { cpu: '2.0', memory: 2G }
    reservations: { cpu: '0.5', memory: 1G }
  netbox_worker:
    limits:       { cpu: '1.0', memory: 1G }
    reservations: { cpu: '0.2', memory: 512M }
  netbox_housekeeping:
    limits:       { cpu: '0.3', memory: 256M }
    reservations: { cpu: '0.05', memory: 64M }
  postgres_netbox:
    limits:       { cpu: '2.0', memory: 2G }
    reservations: { cpu: '0.5', memory: 512M }
  redis:
    limits:       { cpu: '0.5', memory: 256M }
    reservations: { cpu: '0.1', memory: 64M }
  prometheus:
    limits:       { cpu: '2.0', memory: 2G }
    reservations: { cpu: '0.5', memory: 1G }
  node_exporter:
    limits:       { cpu: '0.2', memory: 128M }
    reservations: { cpu: '0.05', memory: 32M }
  grafana:
    limits:       { cpu: '1.0', memory: 1G }
    reservations: { cpu: '0.2', memory: 256M }
  shumoku:
    limits:       { cpu: '1.0', memory: 512M }
    reservations: { cpu: '0.2', memory: 256M }
  zabbix_server:
    limits:       { cpu: '1.0', memory: 1G }
    reservations: { cpu: '0.3', memory: 512M }
  zabbix_web:
    limits:       { cpu: '0.5', memory: 512M }
    reservations: { cpu: '0.1', memory: 128M }
  postgres_zabbix:
    limits:       { cpu: '1.0', memory: 1G }
    reservations: { cpu: '0.3', memory: 512M }
```

各 role の `docker-compose.yaml.j2` で:

```yaml
services:
  {{ service_name }}:
    deploy:
      resources:
        limits:
          cpus: '{{ resources[service_name].limits.cpu }}'
          memory: {{ resources[service_name].limits.memory }}
        reservations:
          cpus: '{{ resources[service_name].reservations.cpu }}'
          memory: {{ resources[service_name].reservations.memory }}
```

---

## 当日運用 — チューニングループ

### 観測

```bash
# 全コンテナの実消費 (5秒毎更新)
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"

# 履歴は Prometheus で
container_memory_max_usage_bytes
rate(container_cpu_usage_seconds_total[5m])
```

### tuning ルール

| 観測値 | 対処 | コマンド |
|---|---|---|
| メモリ使用 > limits の 80% | limits を 1.3x | vars.yml 編集 → `ansible-playbook deploy-<svc>.yml` |
| メモリ使用 < limits の 30% | limits を 0.7x | 同上(他へ枠を空ける) |
| CPU 定常的に limits 張り付き | limits 上げる、サービス分離 | 同上 |
| OOM kill 発生 | limits 上げる + 原因究明 | `dmesg | grep -i 'killed process'` |

### 当日の運用提案

1. デプロイ時に上記値を **そのまま適用**
2. NOC オペレータ 1 名が **`docker stats` を別ターミナルで常時表示**
3. 大きな burst 観測時は当日中に limits を 1.5x に上げて `ansible-playbook deploy-<svc>.yml` で適用
4. イベント終了後、Prometheus の履歴から各サービスの **95th percentile** を取り、次回値を確定

---

## 注意事項

### compose の `reservations` は enforce されない

standalone docker compose (non-Swarm) では `deploy.resources.reservations` は **書いても無視される**。
ドキュメント目的 + Swarm/k8s 移行時の準備として書いておく。

実際に enforce するなら:
- **Swarm mode** (`docker swarm init`)
- または、k3s 移行時の `requests`/`limits` (k8s 標準) に翻訳

### CPU pinning は使わない

`cpuset: "0-2"` で物理コア固定もできるが、混在ワークロードでは時間共有の方が効率的。
固定するのは latency-critical なもの(例: VRRP heartbeat)に絞る。

### Swap

Ubuntu 24.04 はデフォルトで swapfile (2 GB) を作る。
本構成では **swap 無効化推奨**(`sudo swapoff -a` + fstab から削除)。
理由: メモリ pressure 時に swap でディスク I/O が走ると Prometheus のパフォーマンスが劣化。
OOM になるなら早めに気づきたい。
