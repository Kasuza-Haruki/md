# 集合

如果能提前预估元素个数，建议指定初始容量。

这样做的好处是：

- 减少扩容次数
- 减少数组复制次数
- 提高性能

## 3. ArrayList 为什么扩容 1.5 倍

ArrayList 扩容 1.5 倍，本质上是性能和空间的折中。

- 扩得太小，会频繁扩容
- 扩得太大，会浪费内存

所以 1.5 倍是一个经验上的平衡值。

## 4. ArrayList 是线程安全的吗

ArrayList 不是线程安全的。

如果多个线程并发修改同一个 ArrayList，可能出现：

- 数据覆盖
- 数据丢失
- 扩容异常

## 5. ArrayList 线程不安全怎么解决

常见方式有两种：

- 外部加锁
- 使用 CopyOnWriteArrayList

## 6. CopyOnWriteArrayList 是什么

CopyOnWriteArrayList 是线程安全的 List，底层也是数组。

它的核心思想是：

- 读操作读旧数组
- 写操作复制新数组
- 在新数组上修改
- 修改完成后替换引用

本质上就是写时复制。

## 7. CopyOnWriteArrayList 的适用场景

CopyOnWriteArrayList 适合：

- 读多写少
- 并发读多
- 对读性能要求高

它不适合：

- 写多
- 数据量大
- 实时性要求高

## 8. HashMap 是什么

HashMap 是基于哈希表实现的 key-value 集合。

它的核心作用是：

- 根据 key 快速查找 value

## 9. HashMap 的底层结构

JDK1.7：

- 数组 + 链表

JDK1.8：

- 数组 + 链表 + 红黑树

JDK1.8 引入红黑树，是为了避免链表过长导致查询性能下降。

## 10. HashMap 的 put 流程

HashMap 的 put 流程大致是：

- 先根据 key 的 hash 计算桶下标
- 桶为空，直接插入
- 桶不为空，遍历链表或红黑树
- key 相同，覆盖旧值
- key 不同，插入新节点
- 最后判断是否需要扩容或树化

## 11. HashMap 为什么负载因子是 0.75

负载因子 0.75，本质上是时间和空间的折中。

- 太大，哈希冲突会变多
- 太小，会频繁扩容

所以 0.75 是一个常用的平衡值。

## 12. HashMap 为什么扩容是 2 倍

HashMap 扩容通常是 2 倍，是为了尽量保持数组长度为 2 的幂。

这样做的好处是：

- 便于位运算计算下标
- 让元素分布更均匀
- 降低哈希冲突概率

## 13. HashMap 是线程安全的吗

HashMap 不是线程安全的。

多线程并发修改时可能出现：

- 数据覆盖
- 数据丢失
- 状态不一致

JDK1.7 中并发扩容还可能出现链表成环问题。

## 14. 为什么要有 ConcurrentHashMap

因为 HashMap 线程不安全，而 Hashtable 锁太粗，性能较差。

ConcurrentHashMap 解决的是：

- 多线程下的 Map 安全问题
- 并发性能问题

## 15. ConcurrentHashMap 的实现原理

JDK1.7：

- 使用分段锁

核心思想是把整个表分成多段，每段一把锁，降低锁竞争。

JDK1.8：

- 使用 CAS + synchronized

核心思想是：

- 简单操作优先用 CAS
- 复杂操作再用 synchronized
- 锁粒度细化到单个桶

## 16. 为什么 ConcurrentHashMap 不全用 CAS 或 synchronized

因为 CAS 和 synchronized 适合的场景不同。

CAS 适合：

- 短时间
- 简单
- 单步原子操作

synchronized 适合：

- 复杂
- 耗时长
- 需要遍历和修改多个节点的操作

所以 ConcurrentHashMap 采用两者结合的方式。

## 17. 集合在实际开发中的使用特点

实际开发中最常见的是：

- ArrayList
- HashMap

因为很多集合本来就是：

- 方法内局部变量
- 单线程使用
- 不存在共享并发修改

CopyOnWriteArrayList 和 ConcurrentHashMap 不是没用，而是适用场景更明确。

## 18. 集合这块的整体主线

集合这块最核心的主线就是：

- ArrayList：动态数组
- HashMap：哈希表
- ConcurrentHashMap：线程安全的并发 Map

面试重点一般考：

- 底层结构
- 扩容机制
- 线程安全
- 并发设计思想

# 面试版回答模板

**ArrayList 是什么？**

> ArrayList 底层是数组，本质上是可自动扩容的动态数组，适合按顺序存储元素，并支持根据下标快速访问。

**为什么建议指定 ArrayList 初始容量？**

> 如果能提前预估元素个数，指定初始容量可以减少扩容和数组复制次数，从而提高性能。

**ArrayList 为什么扩容是 1.5 倍？**

> ArrayList 扩容 1.5 倍本质上是性能和空间的折中。扩得太小会频繁扩容，扩得太大又容易浪费内存，所以 1.5 倍是一个经验上的平衡值。

**ArrayList 是线程安全的吗？**

> ArrayList 不是线程安全的。多个线程并发修改同一个 ArrayList 时，可能出现数据覆盖、数据丢失等问题。

**CopyOnWriteArrayList 的原理是什么？**

> CopyOnWriteArrayList 底层也是数组，核心思想是写时复制。写操作时先复制新数组，在新数组上修改，修改完成后再替换引用；读操作直接读旧数组，因此适合读多写少场景。

**HashMap 的底层结构是什么？**

> JDK1.7 的 HashMap 底层是数组加链表，JDK1.8 是数组加链表加红黑树。JDK1.8 引入红黑树是为了避免链表过长时查询性能退化。

**HashMap 的 put 流程是什么？**

> HashMap put 时先根据 key 的 hash 计算桶下标；桶为空则直接插入；桶不为空则遍历链表或红黑树，key 相同则覆盖旧值，key 不同则插入新节点，最后再判断是否需要扩容或树化。

**HashMap 为什么负载因子是 0.75？**

> 负载因子 0.75 本质上是时间和空间的折中。太大容易增加哈希冲突，太小又会频繁扩容，所以 0.75 是一个常用平衡值。

**HashMap 为什么扩容是 2 倍？**

> HashMap 扩容通常是 2 倍，是为了尽量保持数组长度为 2 的幂，便于位运算计算下标，并让元素分布更均匀。

**HashMap 是线程安全的吗？**

> HashMap 不是线程安全的。多线程并发修改时可能出现数据覆盖、数据丢失等问题，JDK1.7 中并发扩容还可能出现链表成环。

**ConcurrentHashMap 的实现原理是什么？**

> JDK1.7 的 ConcurrentHashMap 使用分段锁，JDK1.8 使用 CAS 加 synchronized。JDK1.8 的核心思想是简单操作优先 CAS，复杂操作再用 synchronized，并且把锁粒度细化到单个桶。

**为什么 ConcurrentHashMap 不全用 CAS，也不全用 synchronized？**

> 因为 CAS 适合短时间、简单的原子操作，而复杂操作如果全用 CAS 会导致大量自旋、浪费 CPU；synchronized 更适合保护遍历链表、插入节点、树化判断这类复杂操作，所以 ConcurrentHashMap 采用两者结合的方式。