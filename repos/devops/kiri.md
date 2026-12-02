---
name: "kiri"
repo_url: "https://github.com/libracoder/kiri"
article_url: ["https://runkiri.com", "https://docs.runkiri.com"]
category: "devops"
tags: ["容器","Docker","Rust","macOS","虚拟化","Kubernetes","k3s","Compose","BuildKit","本地开发"]
language: "Rust"
stars: 15312
status: "收藏"
date_added: "2026-12-02"
---

## 一句话
用 Rust 重写的**轻量容器运行时**，目标是替掉 Docker Desktop：兼容 `docker` CLI / Compose / buildx，容器启动 2.5 ms 量级、常驻 15 MB，还顺带送单节点 Kubernetes、Linux 机器和公网端口分享。

## 内容与亮点
- **性能是卖点**：macOS 上 `alpine` 跑 `true` 再删除，走 Docker Engine API 的 p50 是 **2.55 ms**（Docker Desktop 213 ms、OrbStack 380 ms），p99 4.72 ms；走 `docker` CLI 是 14.2 ms（大头是 CLI 自身启动）。VM 冷启 112 ms、睡眠唤醒约 150 ms、空闲时 daemon 约 15 MB、每个容器没有 shim 常驻
- **兼容方式很干净**：实现 Docker Engine API 并注册自己的 context，`docker --context kiri run ...` 即用；不想每次都带参数就 `docker context use kiri`，不覆盖原有 context
- **本地域名**：每个容器一个 `http://<name>.kiri.local`，Compose 是 `<service>.<project>.kiri.local`，HTTPS 用自建 CA
- **超出「容器」的部分**：`kiri k8s start` 约 20 秒起单节点 k3s（LoadBalancer 发布到 localhost）；`kiri machine create dev --distro ubuntu` 起带 sudo / systemd 的 Linux 机器；`kiri share 3000` 把端口或容器暴露到公网（即「免费 Ngrok 替代」）；USB 设备直通还是 beta
- **迁移友好**：`kiri import` 从 OrbStack 或 Docker Desktop 搬镜像、卷、容器；原生窗口 + 菜单栏 + 42 种语言
- **诚实的短板**：Linux 对比表里它 6 项赢 5 项，但**发布端口的批量吞吐只有 10.3 Gbit/s（Docker Engine 100.7）**，因为它在用户态转发——Web 应用没事，大文件传输看得出来
- **工程样本价值**：`bench/` 里有完整可复现的六引擎对比脚本与实测报告（Ubuntu 2026-10-26、Windows 2026-10-25），`bench/results.json` 结构化存结果；自更新会校验 SHA-256 与签名

## 如何使用
```bash
# 桌面 App（装到 /Applications）
brew install --cask libracoder/kiri/kiri
# 或只要 CLI + 后台服务
brew install libracoder/kiri/kiri && brew services start kiri && kiri setup

docker --context kiri run --rm alpine echo hello
docker --context kiri compose up -d
kiri k8s start                                   # 单节点 k3s，作为 kiri kubectl context
kiri import                                      # 从 OrbStack / Docker Desktop 迁移
```
要求 macOS 14+（Apple silicon 或 Intel）、Windows 10/11 + WSL 2、或主流 Linux；amd64 镜像在 Apple silicon 上经 Rosetta 运行。

## 对我的价值
我机器上已经有 **colima + lima + docker 29.9.3**（context 指向 colima），「在 macOS 上跑容器」这件事已经被覆盖且稳定，所以现在不装——为一个 1 个月大、91 个 open issue 的新运行时改默认 context 不划算。**收藏的价值有两块**：一是它用独立 context 的接入方式，意味着想试随时可试、`docker context use colima` 就能退回，不用卸载任何东西；二是 `bench/` 那套六引擎可复现对比是我见过写得较扎实的性能评测样本，做量化/回测的基准报告时可以直接借它的表格与口径（同一 CLI、同一镜像、同一台机器、median + p50/p99）。

## 实践心得（待实践）
> 用户手动实践后，把踩坑、结论、是否推荐写在这里。未实践前保留「待实践」。
