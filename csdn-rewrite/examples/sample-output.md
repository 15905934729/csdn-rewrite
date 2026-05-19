# 一文搞懂 Docker 容器网络模型：Bridge、Host、Overlay 全解析

> 摘要：深入解析 Docker 三种核心网络模式的工作原理、适用场景及配置方法，帮助你在实际项目中做出正确的网络方案选择。

## 前言

在使用 Docker 部署微服务时，容器间的网络通信是绑不开的话题。很多开发者能熟练编写 Dockerfile，却对容器网络一知半解——容器之间怎么互相访问？怎么暴露服务给外部？多主机之间的容器如何通信？

本文将系统讲解 Docker 的三种核心网络模式，读完你将能够：

- 理解每种网络模式的底层原理
- 根据场景选择合适的网络方案
- 解决常见的容器网络问题

## 核心概念

### Docker 网络模型概览

Docker 网络基于 **CNM（Container Network Model）** 构建，核心包含三个组件：

- **Sandbox**：容器的网络命名空间，隔离网络栈
- **Endpoint**：将 Sandbox 连接到 Network 的虚拟网络接口
- **Network**：一组可以互相通信的 Endpoint 集合

![Docker CNM 架构图](./diagrams/docker-network-diagram-01.svg)

### Bridge 模式（默认）

Bridge 是 Docker 的**默认网络模式**。创建容器时如果不指定网络，就会接入 `docker0` 网桥。

**工作原理：**

```mermaid
graph TD
    H[宿主机] --> B[docker0 网桥]
    B --> V1[veth pair]
    B --> V2[veth pair]
    B --> V3[veth pair]
    V1 --> C1[容器A]
    V2 --> C2[容器B]
    V3 --> C3[容器C]
    B --> NAT[NAT] --> Internet[外网]
```

1. Docker 在宿主机创建虚拟网桥 `docker0`
2. 每个容器分配一对 veth pair（虚拟以太网设备）
3. 一端接入容器，另一端接入网桥
4. 容器通过网桥实现互通，通过 NAT 访问外网

```bash
# 查看默认网桥
docker network inspect bridge

# 创建自定义网桥（推荐）
docker network create --driver bridge my-network

# 运行容器并接入自定义网桥
docker run -d --network my-network --name app nginx
```

**适用场景：** 单主机上多容器互通，开发和测试环境首选。

### Host 模式

Host 模式下容器**直接使用宿主机的网络栈**，没有网络隔离。

```bash
docker run -d --network host --name app nginx
```

**优势：** 网络性能优秀，无 NAT 开销
**劣势：** 端口冲突风险，丧失网络隔离

**适用场景：** 对网络性能极度敏感的场景（如高频交易、实时音视频）。

### Overlay 模式

Overlay 网络通过 **VXLAN 隧道**实现跨主机容器通信，是 Docker Swarm 和多主机部署的核心。

![Overlay 网络跨主机通信流程](./diagrams/docker-network-diagram-02.svg)

```bash
# 初始化 Swarm（如果尚未初始化）
docker swarm init

# 创建 Overlay 网络
docker network create --driver overlay --attachable my-overlay

# 在不同主机上运行容器接入同一 Overlay
docker run -d --network my-overlay --name service-a app-image
```

**适用场景：** 多主机容器编排、微服务集群通信。

## 三种模式对比

| 特性 | Bridge | Host | Overlay |
|------|--------|------|---------|
| 网络隔离 | 有 | 无 | 有 |
| 跨主机通信 | 不支持 | 不支持 | 支持 |
| 性能 | 中等 | 优秀 | 较低（隧道开销） |
| 配置复杂度 | 低 | 最低 | 中等 |
| 典型场景 | 开发/单机部署 | 高性能需求 | 集群/微服务 |

## 总结

- **开发测试**用 Bridge（自定义网桥优于默认）
- **极致性能**用 Host（牺牲隔离换性能）
- **多主机集群**用 Overlay（生产环境标配）

选择网络模式没有银弹，关键是理解每种模式的 trade-off，根据实际需求做权衡。

---
> 如果觉得本文对你有帮助，欢迎点赞收藏关注，后续持续更新更多技术干货。
