# Graylog 7 — Operations Guide

> Build a single-VM Graylog 7.1 SIEM with MongoDB 8.0 and OpenSearch 2.x on Ubuntu 24.04, then validate, operate, and troubleshoot it.

![Category](https://img.shields.io/badge/category-security_operations-C53030?style=flat-square) ![Graylog](https://img.shields.io/badge/Graylog-7.1-FF3633?style=flat-square&logo=graylog&logoColor=white) ![OpenSearch](https://img.shields.io/badge/OpenSearch-2.19-005EB8?style=flat-square&logo=opensearch&logoColor=white) ![Status](https://img.shields.io/badge/status-production-2F855A?style=flat-square)

## At a Glance

| | |
|---|---|
| **Host** | VMGRAY01 · Ubuntu Server 24.04 · 2–4 vCPU / 8–16 GB RAM / 100+ GB disk |
| **Versions** | Graylog 7.1 · OpenSearch 2.19 · MongoDB 8.0 · OpenJDK 17 |
| **Ports** | `9000` (web/API) · input ports per source · `9200` and `27017` localhost only |
| **Access** | `https://<vmgray01-ip>:9000` or `http://` if no TLS proxy |
| **Credentials** | `<from password manager>` |
| **Depends on** | Proxmox VM with CPU type `host` (AVX) |
| **Start order** | MongoDB → OpenSearch → Graylog |

---

## Prerequisites

- [ ] Proxmox node whose CPU supports AVX
- [ ] Static address or DHCP reservation for the VM
- [ ] Ubuntu Server 24.04 ISO on Proxmox storage

---

## 1 — Create and Prepare the VM

### 1.1 Create the VM

In Proxmox: Ubuntu 24.04 guest, 2+ vCPU, 8+ GB RAM, 100+ GB on `local-lvm`, VirtIO NIC on `vmbr0`, QEMU guest agent on, **CPU type `host`**.

**Expected:** VM boots the Ubuntu installer.

> [!NOTE]
> CPU type `host` exposes AVX for MongoDB 8 but pins the VM to compatible hardware — live migration to a different CPU family won't work.

### 1.2 Base packages and hostname

```bash
sudo apt update && sudo apt -y full-upgrade
sudo apt install -y qemu-guest-agent curl ca-certificates gnupg jq pwgen
sudo systemctl enable --now qemu-guest-agent
sudo hostnamectl set-hostname vmgray01
sudo sed -i 's/^127\.0\.1\.1.*/127.0.1.1\tvmgray01/' /etc/hosts
sudo timedatectl set-timezone <your-timezone>
```

**Expected:** `hostnamectl` shows `vmgray01`; reboot if a new kernel was installed.

### 1.3 Confirm AVX inside the guest

```bash
grep -m1 -o -w avx /proc/cpuinfo || echo "NO AVX IN GUEST"
```

**Expected:** prints `avx`. If not, set the CPU type to `host` (`qm set <vmid> -cpu host`) and restart the VM before going further.

---

## 2 — Install MongoDB 8.0

```bash
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/8.0 multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
sudo apt-get update && sudo apt-get install -y mongodb-org
sudo apt-mark hold mongodb-org
sudo systemctl enable --now mongod
```

**Expected:** `systemctl is-active mongod` → `active`; `ss -tlnp | grep 27017` shows it bound to `127.0.0.1`.

---

## 3 — Install OpenSearch 2.x

### 3.1 Repository and package

```bash
curl -o- https://artifacts.opensearch.org/publickeys/opensearch.pgp | \
  sudo gpg --dearmor --batch --yes -o /usr/share/keyrings/opensearch-keyring
echo "deb [signed-by=/usr/share/keyrings/opensearch-keyring] https://artifacts.opensearch.org/releases/bundle/opensearch/2.x/apt stable main" | \
  sudo tee /etc/apt/sources.list.d/opensearch-2.x.list
sudo apt-get update
sudo env OPENSEARCH_INITIAL_ADMIN_PASSWORD='<from password manager>' apt-get -y install opensearch
sudo apt-mark hold opensearch
```

**Expected:** `dpkg -l opensearch` shows `ii`. If the install fails in the demo configuration step, see Troubleshooting.

### 3.2 Single-node config, bound to localhost

```bash
sudo tee /etc/opensearch/opensearch.yml >/dev/null <<'EOF'
cluster.name: graylog
node.name: ${HOSTNAME}
path.data: /var/lib/opensearch
path.logs: /var/log/opensearch
discovery.type: single-node
network.host: 127.0.0.1
action.auto_create_index: false
plugins.security.disabled: true
EOF
```

> [!WARNING]
> With the security plugin disabled, anyone who can reach port 9200 can read or delete every index. Keep `network.host: 127.0.0.1` — Graylog on the same host is the only client.

### 3.3 Heap and kernel settings

```bash
sudo sed -i 's/^-Xms.*/-Xms4g/; s/^-Xmx.*/-Xmx4g/' /etc/opensearch/jvm.options   # ≤ 50% of RAM
echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/99-opensearch.conf
sudo sysctl --system
sudo systemctl enable --now opensearch
```

**Expected:** `curl -s http://127.0.0.1:9200` returns JSON with `"cluster_name" : "graylog"`; the same request from another host fails.

---

## 4 — Install and Configure Graylog 7.1

### 4.1 Packages

```bash
sudo apt-get install -y openjdk-17-jre-headless
wget https://packages.graylog2.org/repo/packages/graylog-7.1-repository_latest.deb
sudo dpkg -i graylog-7.1-repository_latest.deb
sudo apt-get update && sudo apt-get install -y graylog-server
sudo apt-mark hold graylog-server
```

**Expected:** `dpkg -l graylog-server` shows `ii` and version 7.1.x.

### 4.2 Secrets

```bash
pwgen -N 1 -s 96                                          # → password_secret
read -rsp "Admin password: " P; echo -n "$P" | sha256sum | cut -d' ' -f1; unset P   # → root_password_sha2
```

**Expected:** two values to paste in §4.3. Store the admin password in the password manager.

### 4.3 `server.conf`

Set in `/etc/graylog/server/server.conf`:

```ini
password_secret = <from §4.2>
root_password_sha2 = <from §4.2>
http_bind_address = 0.0.0.0:9000
http_publish_uri = http://<vmgray01-ip>:9000/
elasticsearch_hosts = http://127.0.0.1:9200
```

> [!NOTE]
> Set `elasticsearch_hosts` before Graylog's first start. Graylog 7 uses this key for OpenSearch; there is no `opensearch_hosts`.

### 4.4 Start in order

```bash
sudo systemctl restart mongod
sudo systemctl restart opensearch
sudo systemctl enable --now graylog-server
```

**Expected:** `journalctl -u graylog-server -n 50` shows the web interface started on port 9000, with no MongoDB or OpenSearch connection errors.

---

## 5 — Inputs and Streams

### 5.1 Create one input per source

`System → Inputs → Launch new input`. One input per source on its own port (see the README's input table). Use **Syslog TCP** for RFC-compliant syslog and **Raw/Plaintext TCP** for sources Cribl forwards as JSON or plain lines.

**Expected:** each input shows `RUNNING`; `ss -tlnp` lists every port.

### 5.2 Streams

`Streams → Create stream`, one per purpose (e.g. Linux Auth, Linux System, Proxmox Cluster, Honeypot Alerts). Tick **Remove matches from Default Stream**.

Write stream rule regexes **without** a leading or trailing `.*` — Graylog matches with `find()` already, and the wrapper causes quadratic backtracking on non-matching messages.

**Expected:** `System → Nodes → <node> → Metrics`: `StreamMatcherFilter` time per message stays in single-digit milliseconds or below.

---

## 6 — Validation

```bash
systemctl is-active mongod opensearch graylog-server
sudo ss -tlnp | grep -E ':(27017|9200|9000)\b'
curl -s http://127.0.0.1:9200/_cluster/health | jq .status
logger -T -n 127.0.0.1 -P 5140 -t graylog-test "hello from vmgray01"
```

- [ ] All three services `active`
- [ ] `27017` and `9200` bound to `127.0.0.1` only; `9000` on all interfaces
- [ ] Cluster health `green` or `yellow` (yellow is expected on one node)
- [ ] Web UI login works as `admin`
- [ ] `hello from vmgray01` appears in Search within seconds

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `mongod` exits with `signal=ILL` | AVX not exposed | Set VM CPU type `host`; confirm `avx` in `/proc/cpuinfo` |
| OpenSearch install fails at "demo configuration" | Post-install demo script error | Comment out the `install_demo_configuration.sh` block in `/var/lib/dpkg/info/opensearch.postinst`; `sudo dpkg --configure -a` |
| OpenSearch won't start | `vm.max_map_count` too low | §3.3 |
| "No data nodes found" in the UI | OpenSearch down or wrong `elasticsearch_hosts` | `curl http://127.0.0.1:9200`; fix config; restart Graylog |
| UI not reachable on 9000 | Missing `http_bind_address` or secrets | §4.3; restart `graylog-server` |
| Messages hours behind, process buffer full | Slow stream rules (regex backtracking) | Check `StreamMatcherFilter` timing; remove `.*` wrappers from rules via `PUT /api/streams/{id}/rules/{ruleId}` after testing equivalence |
| Disk filling | Index set retention larger than disk | `System → Indices`: lower max indices or index size for the busiest set |

---

## Quick Reference

```bash
sudo systemctl restart mongod opensearch graylog-server       # in this order
journalctl -u graylog-server -f
curl -s http://127.0.0.1:9200/_cat/indices?v
curl -s http://127.0.0.1:9200/_cluster/health?pretty
sudo ss -tlnp | grep -E ':(27017|9200|9000)\b'
```

---

**Related:** [README](./README.md) · [Detection-Engineering-Runbook](https://github.com/jared-labs/Detection-Engineering-Runbook) · [Cribl-Runbook](https://github.com/jared-labs/Cribl-Runbook)

<sub>Part of the [jared-labs](https://github.com/jared-labs) home lab portfolio · Sanitized for public use · Last updated 2026-12-04</sub>
