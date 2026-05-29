# ssrf.ts — SSRF 防护工具

## 概述

`utils/ssrf.ts` 提供服务端请求伪造（SSRF, Server-Side Request Forgery）防护工具。在 LangChain 工具或 Agent 可能对用户提供的 URL 发起 HTTP 请求时，使用这些函数可以防止请求被重定向到内网地址或云元数据端点。

---

## 常量定义

### `PRIVATE_IP_RANGES`

```typescript
const PRIVATE_IP_RANGES = [
  "10.0.0.0/8",
  "172.16.0.0/12",
  "192.168.0.0/16",
  "127.0.0.0/8",    // 回环地址
  "169.254.0.0/16", // 链路本地
  "0.0.0.0/8",
  "::1/128",        // IPv6 回环
  "fc00::/7",       // IPv6 私有
  "fe80::/10",      // IPv6 链路本地
  "ff00::/8",       // IPv6 多播
];
```

### `CLOUD_METADATA_IPS`

```typescript
const CLOUD_METADATA_IPS = [
  "169.254.169.254",  // AWS/GCP/Azure 元数据
  "169.254.170.2",    // ECS 任务元数据
  "100.100.100.200",  // 阿里云元数据
];
```

### `CLOUD_METADATA_HOSTNAMES`

```typescript
const CLOUD_METADATA_HOSTNAMES = [
  "metadata.google.internal",
  "metadata",
  "instance-data",
];
```

---

## 工具函数

### IP 地址处理

- **`isIPv4(ip)`**：使用正则验证是否为合法 IPv4 地址
- **`isIPv6(ip)`**：通过 `expandIpv6` 验证并展开 IPv6 地址
- **`expandIpv6(ip)`**：将压缩的 IPv6 地址（如 `::1`）展开为完整形式（`0000:0000:...:0001`）
- **`parseIp(ip)`**：将 IP 地址解析为数字数组（IPv4: 4个 0-255 整数；IPv6: 8个 0-65535 整数）
- **`parseCidr(cidr)`**：解析 CIDR 表示法（如 `192.168.0.0/16`）
- **`isIpInCidr(ip, cidr)`**：位运算检测 IP 是否在 CIDR 范围内（同时支持 IPv4/IPv6）

### 公开检测函数

**`isPrivateIp(ip: string): boolean`**

检测 IP 是否属于私有地址范围（RFC 1918、回环、链路本地等）。

**`isCloudMetadata(hostname: string, ip?: string): boolean`**

检测主机名或 IP 是否为已知云元数据端点。

**`isLocalhost(hostname: string, ip?: string): boolean`**

检测是否指向本地地址（`localhost`、`127.x.x.x`、`::1` 等）。

---

## 核心函数：`validateSafeUrl`

```typescript
export function validateSafeUrl(
  url: string,
  options?: { allowPrivate?: boolean; allowHttp?: boolean }
): string
```

验证 URL 是否安全可访问。**不进行 DNS 解析**（仅基于主机名/IP 静态检测）。

**验证流程**：
1. 解析 URL 格式，提取 hostname
2. 检测是否为云元数据端点（**始终拒绝**，即使 `allowPrivate: true`）
3. 检测是否为 localhost（默认拒绝，`allowPrivate: true` 时允许）
4. 检测 URL scheme（仅允许 `http` 和 `https`）
5. 如果 hostname 是 IP，还检测是否为私有 IP

**返回**：通过验证的 URL 字符串；**抛出**：检测失败时抛出带说明的 Error。

---

## 函数：`isSafeUrl(url, options?): boolean`

```typescript
export function isSafeUrl(
  url: string,
  options?: { allowPrivate?: boolean; allowHttp?: boolean }
): boolean
```

`validateSafeUrl` 的非抛出版本，验证失败返回 `false`。

---

## 函数：`isSameOrigin(url1, url2): boolean`

```typescript
export function isSameOrigin(url1: string, url2: string): boolean
```

检测两个 URL 是否同源（scheme + host + port 相同）。使用 `URL` 对象的语义解析，防止通过 URL 变体绕过同源检测。

---

## 设计思路

### 为什么要防 SSRF？

当 LangChain 工具（如 WebBrowser 工具、HTTP 请求工具）接受用户提供的 URL 并发起请求时，攻击者可能：
- 将 URL 指向 `http://169.254.169.254/latest/meta-data/`（AWS 云元数据）获取 IAM 凭证
- 将 URL 指向内网服务（如 `http://192.168.1.1/`）进行内网扫描

### 静态检测的局限性

此模块**不进行 DNS 解析**，因此无法防止通过 DNS 将公网域名解析为私有 IP 的绕过（DNS Rebinding 攻击）。对于需要完整防护的场景，应在发起实际 HTTP 请求后再次验证响应的目标 IP。

---

## 与其他文件的关系

- **`tools/`**（间接）：Web 请求工具应在发起请求前调用 `validateSafeUrl`。
- 各类集成工具实现（如 WebBrowser、HTTP Request）可选择性地使用此模块。
