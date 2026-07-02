## WebSocket做实时的通信

为什么用websocket

属于双向的互动

用户发送弹幕：客户端 -> 服务端
服务端广播弹幕：服务端 -> 客户端

## Spring Cloud做网关

鉴权 限流 路由 过滤等

## 怎么维护连接

**本机内存 Map：维护当前机器上的 WebSocket 连接**
Map<Long, WebSocketSession> userSessionMap;
Map<Long, Set<Long>> roomUserMap;

**Redis / MQ：维护全局连接路由和跨节点消息分发**

Redis 负责维护**全局路由信息**

比如用户在哪台机器 每个房间有哪些服务节点 有哪些用户

## 心跳机制

客户端定时发送ping，服务端返回pong

## 广播(弹幕 礼物特效)与点对点推送(禁烟踢人私人系统)

### 1.websocket订阅自己的频道

业务服务
 ↓
Redis 查询 userId 所在 serverId
 ↓
Redis Pub/Sub 或 MQ 投递到指定 serverId
 ↓
对应 WebSocket 服务
 ↓
本机 Map 找 session
 ↓
推给用户

### 2.统一走MQ

push-message-topic
key = serverId

本机只消费属于自己的消息
