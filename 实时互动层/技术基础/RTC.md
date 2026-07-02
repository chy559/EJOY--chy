# 作用

用于音视频的实时通讯互动

# RTC RESTFUL

调用第三方RTC厂商的API

## 声网服务端基本架构

APP ID：用于识别项目和应用

Channel：RTC通信频道

Token：频道安全鉴权的访问凭证

SD-RTN：底层的实时传输网络

用户：cname uid ip

<img title="" src="file:///var/folders/lj/ycnmvvkx6dx2nn1y9d5wpt1h0000gn/T/TemporaryItems/NSIRD_screencaptureui_I7AFKs/截屏2026-07-02%2014.22.30.png" alt="截屏2026-07-02 14.22.30.png" width="574">

## 如何调用声网服务端API

URL+Header+Body

实现http的基本认证：客户ID拼接客户密钥 Base64编码

**典型的HTTP Basic Authentication 凭证生成方式**

示例：

```java
        HttpClient client = HttpClient.newHttpClient();

        // 创建 HTTP 请求对象
        HttpRequest request = HttpRequest.newBuilder()
               .uri(URI.create("http://api.sd-rtn.com/dev/v1/channel/" + appid))
               .GET()
               .header("Authorization", authorizationHeader)
               .header("Content-Type", "application/json")
               .build();
        // 发送 HTTP 请求
        HttpResponse<String> response = client.send(request,
                HttpResponse.BodyHandlers.ofString());
```

其中header由我上述说的方式生成

功能包括：频道/用户的管理，对用户的封禁（规则的CRUD）

查询频道的信息包括用户列表，频道列表等等

## Webhook

本质上就是一种HTTP回调机制 

**作用：**当第三方组件系统发生事件后，主动通知业务后端

声网的消息通知服务使用 Webhook 向你推送特定事件的通知，订阅的事件发生时，声网业务服务器会将事件消息发送给**声网消息通知服务器**，然后声网消息通知服务器会通过 HTTPS POST 请求将事件通知投递给**你的服务器**。

示例：

  主播开始推流，推流成功后Webhook通知我的后端

  RTC连麦/PK状态通知 可以通过Webhook通知用户的状态

# RTC JAVA SDK

客户端主要负责音视频，服务端主要负责业务管理

能做什么：

1. 服务端加入RTC频道

2. 服务端接收客户端音视频流

3. 服务端向频道发送音视频流

4. 编码/解码 音频/视频

5. 多频道收发流等等

## 代码层面的能力模型

核心能力：让Java服务端像一个RTC用户一样加入频道，通过声网SD-RTN与客户端RTC SDK实时通信

## 代码对象分层

| 层级 | 主要类 | 代码职责 |

| SDK 入口层 | `AgoraService` | 初始化 SDK、创建连接、创建媒体轨道、创建媒体节点工厂、设置全局日志和参数 |

| 频道连接层 | `AgoraRtcConn` | 连接/断开 RTC 频道，注册连接事件，更新 Token，获取本地用户，发送数据流消息 |

| 本地用户层 | `AgoraLocalUser` | 设置角色，发布/取消发布音视频，订阅/取消订阅远端音视频，注册音视频帧 Observer |

| 本地轨道层 | `AgoraLocalAudioTrack`、`AgoraLocalVideoTrack` | 表示要发布到频道里的本地音频/视频流 |

| 媒体发送层 | `AgoraAudioPcmDataSender`、`AgoraAudioEncodedFrameSender`、`AgoraVideoFrameSender`、`AgoraVideoEncodedImageSender` | 把 PCM、编码音频、YUV、编码视频喂给本地轨道 |

| 媒体接收层 | `IAudioFrameObserver`、`IAudioEncodedFrameObserver`、`IVideoFrameObserver2`、`IVideoEncodedFrameObserver` | 通过回调拿到远端 PCM、编码音频、YUV、编码视频 |

## 创建连接并加入RTC频道

AgoraRtcConn管理SDK与RTC频道之间的连接，需要异步监听连接状态的变化和事件，connect需要token user_id chan_id

## 通过本地用户发布和订阅媒体

publish：发送本地的音频track到频道

subscribe：订阅频道中某个用户

## 服务端发送自定义的音视频流

PcmSender由工厂模式AgoraMediaNodeFactory创造，创建track后可让本地用户发送至频道

Yuv视频同上

## 服务端接收客户端媒体流

接收媒体流不是主动read 而是注册Observe，由SDK在收到帧时回调

由localUser注册监听接口

## 连接事件 用户事件 token续期 数据流消息

AgoraRtcConn监听连接事件：连接 标记重连 清理用户远端资源...

## 典型代码时序

```text
服务启动

-> new AgoraService()

-> service.initialize(config)

-> service.setLogFile(...)
需要进入频道

-> service.agoraRtcConnCreate(new RtcConnConfig())

-> conn.registerObserver(...)

-> conn.connect(token, channelName, userId)

-> 等待 onConnected

需要发流

-> service.createMediaNodeFactory()

-> factory.createAudioPcmDataSender() / createVideoFrameSender()

-> service.createCustomAudioTrackPcm(...) / createCustomVideoTrackFrame(...)

-> track.setEnabled(1)

-> conn.getLocalUser().publishAudio(...) / publishVideo(...)

-> 业务线程按帧调用 sender.send(...)

需要收流

-> conn.getLocalUser().registerAudioFrameObserver(...)

-> conn.getLocalUser().registerVideoFrameObserver(...)

-> 在回调里处理 PCM/YUV/编码帧

退出频道

-> unpublishAudio / unpublishVideo

-> unregisterObserver

-> conn.disconnect()

-> destroy track / sender / observer / conn

服务退出

-> service.destroy()
```
