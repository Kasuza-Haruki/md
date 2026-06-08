# Kafka 简明笔记

## 一、基本概念

### 1. Kafka
Kafka 是分布式消息队列/流平台，常用于：
- 异步解耦
- 削峰填谷
- 提高吞吐

一句话：
> Kafka 是一个按 Partition 切分的分布式消息日志系统。

---

### 2. Topic
Topic 是消息的逻辑分类。

例如：
- `order-topic`
- `payment-topic`

一句话：
> Topic 是“消息类别名”。

---

### 3. Partition
Partition 是 Topic 的分区，是实际存储和消费分配单位。

特点：
- Topic 会拆成多个 Partition
- Partition 内有序
- Topic 全局不保证有序

一句话：
> Topic 是逻辑概念，Partition 是真正存消息和分配消费的单位。

---

### 4. Broker
Broker 是 Kafka 集群中的一个节点实例。

特点：
- 一个 Kafka 集群由多个 Broker 组成
- Partition 的副本分布在不同 Broker 上

一句话：
> Broker 就是 Kafka 集群里的一台服务节点。

---

### 5. Consumer Group
Consumer Group 是消费者组。

特点：
- 同组内共同消费一个 Topic 的多个 Partition
- 同组内一个 Partition 同一时刻只能给一个 Consumer
- 不同组可以同时消费同一个 Partition

一句话：
> Consumer Group 是一组共同分摊消息的消费者。

---

### 6. Offset
Offset 是消息在某个 Partition 中的位置编号。

注意：
- Offset 必须结合 Partition 看
- 不同 Partition 都会从 0 开始编号

一句话：
> Offset 是 Partition 内消息的位置，不是全局唯一编号。

---

### 7. Replica（副本）
一个 Partition 会有多个副本：
- 1 个 Leader
- 多个 Follower

作用：
- 高可用
- 容灾
- 故障切换

一句话：
> 分布在多个 Broker 上的是 Partition 的完整副本，不是 Partition 被切碎。

---

## 二、我目前容易不清晰的点

### 1. 消费者订阅的是 Topic 还是 Partition？
结论：
> 代码层面订阅 Topic，运行时实际消费的是 Partition。

---

### 2. 一个 Partition 能被多个消费者消费吗？
结论：
- 同一个消费者组内：不能
- 不同消费者组之间：可以

---

### 3. 一个 Partition 会被拆开分散到不同 Broker 吗？
结论：
> 不会。Partition 不会被切碎，分散在不同 Broker 上的是它的多个完整副本。

---

### 4. Offset 是谁维护的？
结论：
> 消费进度是按 `consumer group + topic + partition` 维度维护的，不是一个消费者组只有一个总 offset。

---

### 5. 提交 Offset 提交的是什么？
结论：
> 提交的是“下次从哪个 offset 开始继续消费”，不是“这次消费了哪条消息”。

---

### 6. Offset 存在哪里？
结论：
> 消费者组提交的 Offset 存在 Kafka 内部 Topic `__consumer_offsets` 中，不是写回原业务 Topic。

---

### 7. 为什么自动提交可能丢消息？
结论：
> 因为业务还没处理完，Offset 可能已经提交了，服务一挂，消息就不会再投递了。

---

### 8. 为什么手动提交可能重复消费？
结论：
> 因为业务已经成功了，但 Offset 还没提交成功就挂了，重启后会从旧位置再消费一次。

---

### 9. 为什么 Kafka 常说 At Least Once + 幂等？
结论：
> 因为大多数业务更怕丢消息，允许一定重复，所以常用“至少一次消费 + 业务幂等”。

---

### 10. 幂等和 CAS 是一回事吗？
结论：
> 不是。CAS 解决并发竞争，幂等解决重复执行。

---

### 11. Kafka 的并发能力主要来自什么？
结论：
> 主要来自 Partition，不是副本数，也不是消费者组数。

---

### 12. 为什么 Kafka 只能保证 Partition 内有序？
结论：
> 因为不同 Partition 是并行写入、并行消费的，没有全 Topic 的统一顺序。

---

### 13. Rebalance 是什么？
结论：
> Rebalance 是消费者组内部重新分配 Partition 的机制。

---

### 14. Rebalance 为什么会导致重复消费？
结论：
> 因为旧 Consumer 可能处理了消息但还没提交最新 Offset，新 Consumer 接手后会从旧 Offset 继续读。

---

## 三、面试容易答不清的问题 + 参考答案

### 1. Kafka 中 Topic、Partition、Broker、Consumer Group 分别是什么？
参考答案：
> Topic 是消息的逻辑分类；Partition 是 Topic 的实际存储和消费分配单位；Broker 是 Kafka 集群中的节点；Consumer Group 是一组共同消费 Topic 下多个 Partition 的消费者，并按 Partition 维度维护消费进度。

---

### 2. 消费者订阅的是 Topic 还是 Partition？
参考答案：
> 代码层面订阅的是 Topic，但 Kafka 运行时会把 Topic 拆成多个 Partition，再把 Partition 分配给不同 Consumer 实际消费，所以逻辑上订阅 Topic，实际消费发生在 Partition 层面。

---

### 3. 一个 Partition 能不能同时被多个消费者消费？
参考答案：
> 在同一个消费者组内不能，因为会导致 Partition 内顺序和 Offset 提交冲突；在不同消费者组之间可以，因为每个组维护自己独立的 Offset，互不影响。

---

### 4. Offset 到底是什么？
参考答案：
> Offset 是消息在某个 Partition 中的位置编号。消费者组还会按 `group + topic + partition` 维度维护消费进度，表示下次从哪个 Offset 开始继续消费。

---

### 5. 提交 Offset 是什么意思？
参考答案：
> 提交 Offset 的含义是记录某个消费者组在某个 Topic 的某个 Partition 上，下次应该从哪个位置继续消费，而不是记录“这次消费了哪条消息”。

---

### 6. 自动提交和手动提交 Offset 有什么区别？
参考答案：
> 自动提交性能简单，但可能出现业务未处理成功、Offset 已提交的情况，从而导致消息丢失；手动提交通常在业务成功后再提交，可以降低消息丢失风险，但如果业务成功后 Offset 还没提交就宕机，则可能导致重复消费。

---

### 7. At Most Once、At Least Once、Exactly Once 分别是什么？
参考答案：
> At Most Once 表示最多消费一次，可能丢但不容易重复；At Least Once 表示至少消费一次，可能重复但尽量不丢；Exactly Once 表示既不丢也不重，但工程上实现条件较高，实际更常见的是 At Least Once + 幂等。

---

### 8. 幂等性是什么？
参考答案：
> 幂等性指同一个操作执行一次和执行多次，最终结果一致。比如支付成功消息重复投递时，订单状态最终仍然只是 `PAID`，不会重复加积分、重复发券。

---

### 9. Kafka 的并发能力为什么主要来自 Partition？
参考答案：
> 因为 Partition 是 Kafka 的消费分配单位。同一个消费者组内，不同 Consumer 可以并行消费不同 Partition，因此消费并发上限主要受 Partition 数量限制。副本主要解决高可用，不主要解决并发。

---

### 10. 为什么 Kafka 只能保证 Partition 内有序？
参考答案：
> 因为一个 Topic 会拆成多个 Partition，不同 Partition 独立写入、独立消费，各自维护自己的 Offset，没有全局统一顺序，因此 Kafka 只能保证单个 Partition 内有序。

---

### 11. Rebalance 是什么？有什么影响？
参考答案：
> Rebalance 是 Kafka 在消费者组成员、订阅 Topic 或 Partition 数变化时，对 Partition 重新分配的过程。它会导致短暂消费停顿，如果旧 Consumer 处理了消息但还没提交最新 Offset，就可能引发重复消费。

---

### 12. 为什么项目里的秒杀异步下单适合用 Kafka？
参考答案：
> 因为秒杀场景瞬时并发高，如果同步完成扣库存和创建订单，会把数据库写压力集中打爆。Kafka 可以把这部分逻辑异步化，起到削峰填谷、缩短接口响应时间和提升系统吞吐的作用。

---

## 四、我现在最该记住的 8 句话

1. Topic 是逻辑分类，Partition 是实际存储和消费单位。
2. 同组内一个 Partition 同一时刻只能由一个 Consumer 消费。
3. 不同消费者组可以同时消费同一个 Partition。
4. Offset 是 Partition 内消息的位置编号。
5. 提交 Offset 记录的是“下次从哪里开始消费”。
6. 自动提交可能丢消息，手动提交可能重复消费。
7. Kafka 工程上常见方案是 At Least Once + 幂等。
8. Kafka 的并发能力主要来自 Partition，副本主要解决高可用。