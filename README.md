# Smokescreen HA Proxy – Secure HTTP CONNECT Gateway

🚀 **Smokescreen HA Proxy** is a secure, high-performance **HTTP CONNECT proxy** designed to control and protect outbound traffic using **strict ACL (Access Control List) policies**.  
This project is a **custom fork and enhancement** of Stripe’s Smokescreen with additional deployment and configuration improvements.

It is used to:
- Securely control outbound internet access
- Prevent internal IP and SSRF attacks
- Enforce hostname-based egress policies
- Centralize and audit outbound traffic
- Support production-grade proxying with rate-limiting & monitoring

---

## 🔐 Why Smokescreen Is Needed

Without an egress proxy:
- Any compromised service can access **internal networks**
- Malicious code can call **unknown external APIs**
- No control over which domains can be contacted

**Smokescreen solves this by acting as a security gatekeeper.**

---

## 🧠 How Smokescreen Works (Simple Explanation)

1. Client sends an **HTTP CONNECT** request to Smokescreen  
2. Smokescreen:
   - Validates the **hostname using ACL**
   - Resolves DNS and checks if IP is **public or private**
   - Applies **IP allow/deny rules**
   - Applies **rate limits**
3. If everything is valid → ✅ Traffic is allowed  
4. If anything violates policy → ❌ Request is blocked

---

## ✅ Key Features

- 🔒 Hostname-based ACL enforcement
- 🌐 Public vs Private IP protection
- 🚦 Rate limiting & concurrency control
- 📊 Prometheus metrics support
- 🛡️ Prevents SSRF & data exfiltration
- ⚙️ Fully configurable via YAML & CLI
- 🔍 DNS resolution control
- 📈 Stats & socket monitoring

---

## 🧩 ACL File Explanation

### Example ACL File

```yaml
version: v1

services: []

default:
  project: internet
  action: enforce
  allowed_domains:
    - google.com
    - www.google.com
    - api.github.com

global_deny_list: []

global_allow_list: []
````

### ✅ What This Means

| Field               | Meaning                                     |
| ------------------- | ------------------------------------------- |
| `version: v1`       | ACL format version                          |
| `services: []`      | No per-service role-based rules defined     |
| `default`           | Rule applied to all clients                 |
| `project: internet` | Logical project name                        |
| `action: enforce`   | **STRICT MODE** – Only allowed domains work |
| `allowed_domains`   | Only these domains are allowed              |
| `global_deny_list`  | Globally blocked domains                    |
| `global_allow_list` | Always-allowed domains                      |

### 🔎 Result of This Config

* ✅ `google.com` → Allowed
* ✅ `api.github.com` → Allowed
* ❌ `facebook.com` → Blocked
* ❌ Any **internal/private IP** → Blocked

---

## 🛠️ Build & Installation

### ✅ 1. Install Go

```bash
sudo apt install golang -y
go version
```

---

### ✅ 2. Clone Your Repository

```bash
git clone https://github.com/Sidhu1504/Smokescreen-HA-Proxy-HTTP-Connect.git
cd Smokescreen-HA-Proxy-HTTP-Connect
```

---

### ✅ 3. Build Binary

```bash
go build -o smokescreen
```

---

## 🚀 Run Smokescreen (Production Example)

```bash
sudo ./smokescreen \
  --listen-ip 0.0.0.0 \
  --listen-port 4750 \
  --egress-acl-file /etc/smokescreen.acl \
  --unsafe-allow-private-ranges
```

---

## 🌐 Test Using CURL

```bash
curl -x http://127.0.0.1:4750 https://www.google.com
```

✅ Allowed domain → Works
❌ Blocked domain → Denied

---

## 🚦 Rate Limiting Example

```bash
./smokescreen --max-concurrent-requests=100 --max-request-rate=50
```

---

## 📊 Enable Prometheus Metrics

```bash
./smokescreen \
  --expose-prometheus-metrics \
  --prometheus-port 9810
```

Access:

```
http://localhost:9810/metrics
```

---

## 🔍 Security Benefits

* ✅ Prevents SSRF attacks
* ✅ Stops internal IP scanning
* ✅ Prevents hidden data leaks
* ✅ Centralized egress security
* ✅ Fully auditable outbound traffic

---

## 🧪 Development & Testing

```bash
go test ./...
```

---

# ✅ **SYSTEMD SERVICE FILE (Production Ready)**

Create this file:

```bash
sudo nano /etc/systemd/system/smokescreen.service
````

### 📄 `smokescreen.service`

```ini
[Unit]
Description=Smokescreen HA Proxy Service
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/smokescreen
ExecStart=/opt/smokescreen/smokescreen \
  --listen-ip 0.0.0.0 \
  --listen-port 4750 \
  --egress-acl-file /etc/smokescreen.acl \
  --unsafe-allow-private-ranges

Restart=always
RestartSec=5
LimitNOFILE=100000

[Install]
WantedBy=multi-user.target
```

---

## ✅ Enable & Start Service

After creating the systemd service file, reload systemd and start Smokescreen:

```bash
sudo systemctl daemon-reload
sudo systemctl enable smokescreen
sudo systemctl start smokescreen
sudo systemctl status smokescreen
````

If everything is configured correctly, your Smokescreen proxy should now be:

* ✅ Running as a background service
* ✅ Automatically starting on system boot
* ✅ Ready to securely control outbound traffic

---

## 🧪 Health Check (Optional but Recommended)

Test if the proxy is working:

```bash
curl -x http://127.0.0.1:4750 https://www.google.com
```

✅ If it loads → Smokescreen is working
❌ If blocked → Check ACL or logs

Check logs:

```bash
journalctl -u smokescreen -f
```

---

## 🤝 Contributing

This is a personal fork with custom production enhancements.
If you’d like to improve it:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

## ⭐ Support & Feedback

If this project helped you, consider:

* Giving it a ⭐ on GitHub
* Sharing feedback or improvements
* Reporting issues via GitHub Issues

---

## 🧑‍💻 Maintainer

This project is **independently maintained and customized** by:

**Sidhant Bote**
🔗 GitHub: [https://github.com/Sidhu1504](https://github.com/Sidhu1504)

This is a **fork with custom production changes**, not the original Stripe-maintained version.

---

## 📜 License

This project is licensed under the **Apache 2.0 License**.
You are free to use, modify, and distribute it under the license terms.

---

🚀 **Happy Secure Proxying with Smokescreen HA Proxy!**
