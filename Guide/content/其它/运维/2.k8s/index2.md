---
title: k8s2
weight: 21
date: 2026-11-27
draft: false
---

# Kubernetes 的三种探针

1. 启动探针问“启动完成了吗”
2. 存活探针问“程序还能继续工作吗”
3. 就绪探针问“这个 Pod 现在能接新请求吗”。

三种探针都由节点上的 kubelet 执行。选择探针时，可以先想清楚检查失败后希望 Kubernetes 做什么。

## 三种探针有什么区别？

| 探针 | 什么时候检查 | 连续失败达到 `failureThreshold` 后 |
| --- | --- | --- |
| `startupProbe`（启动） | 每次容器启动时检查，首次成功后结束。在它成功前，另两种探针都会等待。 | kubelet 终止这个容器，再按重启策略处理。适合为初始化较慢的应用留出时间。 |
| `livenessProbe`（存活） | 启动探针通过后独立、定期检查，无须等待就绪探针成功。 | kubelet 终止这个容器，再按重启策略处理。适合检测进程仍在、程序却因死锁无法继续工作的情况。 |
| `readinessProbe`（就绪） | 启动探针通过后独立、定期检查，运行期间可以反复在就绪和未就绪之间切换。 | kubelet 将 Pod 标记为未就绪，容器继续运行。默认情况下，Service 暂停向它转发新连接，等 Pod 恢复就绪后再转发。 |

## 从启动到接收流量

假设一个 API 启动时要加载本地索引，之后还要预热缓存才能处理查询。下面的 Pod 使用两个 HTTP 接口，应用需要在 8080 端口实现它们。

1. **加载索引时**，`/healthz` 返回 503，启动探针继续等待。示例每 10 秒检查一次，允许连续失败 30 次，给应用约 5 分钟启动时间。
2. **索引加载完成后**，`/healthz` 返回 200，启动探针结束。此时存活检查可以通过。缓存仍在预热，`/ready` 继续返回 503，直到应用能处理查询才返回 200。
3. **运行中发生故障时**，先判断重启能否解决问题。如果应用仍能响应，但暂时无法提供查询，让 `/ready` 失败，给它恢复的时间。如果应用死锁，连 `/healthz` 也持续超时，存活探针会触发容器重启。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probe-demo
spec:
  restartPolicy: Always
  containers:
    - name: my-app
      image: my-slow-app:v1
      startupProbe:
        httpGet:
          path: /healthz
          port: 8080
        periodSeconds: 10
        failureThreshold: 30
      livenessProbe:
        httpGet:
          path: /healthz
          port: 8080
        periodSeconds: 10
        failureThreshold: 3
      readinessProbe:
        httpGet:
          path: /ready
          port: 8080
        periodSeconds: 5
        failureThreshold: 2
```

## 面试追问：MySQL 连不上，该让哪个探针失败？

看应用还能处理哪些请求。如果所有查询都依赖 MySQL，就让就绪检查失败，暂停接收新流量。如果还能用缓存提供有效结果，可以保持就绪，继续处理请求。两种情况下，存活探针都应检查应用自身能否继续工作。把 MySQL 连通性写进存活检查，会让所有依赖它的副本在数据库故障时一起重启。
