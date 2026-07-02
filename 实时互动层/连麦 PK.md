## 需求

连麦PK 对延迟要求高，主播和连麦用户需要接近实时的看到听到对方

方案：

```
主播、连麦用户、PK 对方主播
  -> RTC 房间，低延迟互动

普通观众
  -> CDN 拉流，看混流后的直播画面
```

## 总的架构

主播端 / 连麦用户端
  -> RTC SDK 加入 RTC 房间
  -> 实时上行音视频

RTC 服务 / 媒体云
  -> 多人实时互动
  -> 混流
  -> 推混流结果到 CDN

普通观众
  -> CDN 拉流
  -> WebSocket 接收连麦/PK 状态、分数、礼物消息

Java 后端
  -> 连麦申请、邀请、同意、拒绝
  -> RTC token 生成
  -> 连麦/PK 状态机
  -> PK 分数统计
  -> MQ 事件
  -> WebSocket 状态推送

## 链路

1. 观众申请连麦：

-> linkmic-service 校验用户状态、直播间状态、连麦权限
-> 写连麦申请记录
-> WebSocket 点对点推送给主播
-> 主播同意或拒绝

2. 主播同意连麦

-> linkmic-service 校验主播身份
-> 更新申请状态为 ACCEPTED
-> rtc-auth-service 生成连麦用户 RTC token
-> 写连麦 seat 状态
-> WebSocket 通知连麦用户加入 RTC
-> WebSocket 通知直播间连麦状态变化

3. 连麦用户加入RTC    

客户端调用RTC SDK加入房间，RTC回调用户成功，更新状态，通知直播间



PK 类似，主要是要检验直播的状态

Java后端不直接处理音视频，但要负责生成RTC token，生成token之前要先校验
