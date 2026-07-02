## 适合什么

更加轻量适合实时的消息

## Token由服务端签发

- 校验业务登录态。
- 校验用户是否允许进入直播间。
- 生成 RTM `userId`。
- 生成并返回 RTM Token、`appId`、频道名。
- 不把 App Certificate 下发到客户端。

## Message Channel承载直播间公共消息

## 服务端用RESTful Publish发布可信消息

可以发送礼物消息等

## 历史消息能用，但不要当完整IM用
