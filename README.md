# MisakaNetwork

MisakaNetwork 为 NeoForge 模组提供有方向的消息、请求与响应（RPC），以及可按连接协商的游戏通道。Minecraft、NeoForge 和框架版本见 [gradle.properties](gradle.properties)。

## 构建与联调

使用 Java 25。在本仓库运行 `./gradlew :core:test :core:jar`，产物位于 `core/build/libs/`。传输和监听器基准分别使用 `:core:transportBenchmark` 和 `:core:listenerBenchmark`。

与 AcademyCraft-Reborn 联调时，将两个仓库放在同一父目录，或在游戏项目中设置 `MISAKA_NETWORK_DIR` 指向框架根目录。组合构建会使用本地源码。旧版消息基类、注解和注册字段的调用方需要随框架一起重新编译。

在游戏仓库运行 `./dev misaka`，检查框架测试、API 边界以及嵌入 JAR 的坐标和字节。用 `./dev smoke network` 检查集成服务器上的登录、RPC、批次顺序和重新连接。远端传输与多客户端行为需要独立服务器验证。

## 注册与发送

普通消息实现 `Clientbound` 或 `Serverbound`。请求实现 `ClientboundRequest<R>` 或 `ServerboundRequest<R>`，响应使用独立数据类。每个具体类只对应一个同步注册项。注册时延迟取得编解码器，接收时按当前同步表解析数字 ID。

```java
public final class ExamplePackets {
    public record Ping(int value) implements Serverbound {}
    public record Query(int value) implements ServerboundRequest<Answer> {}
    public record Answer(int value) {}

    public static final PacketRegistry TYPES = new PacketRegistry("example");
    public static final PacketType<Ping> PING = TYPES.serverbound(
            "ping", Ping.class, () -> ByteBufCodecs.INT.map(Ping::new, Ping::value));
    public static final ServerboundRpc<Query, Answer> QUERY = TYPES.serverboundRpc(
            "query", Query.class, () -> ByteBufCodecs.INT.map(Query::new, Query::value),
            "answer", Answer.class, () -> ByteBufCodecs.INT.map(Answer::new, Answer::value));

    public static void register(IEventBus modBus) {
        TYPES.register(modBus);
        MisakaNetworkServer.NETWORK_MANAGER.register(ExamplePackets.class);
        MisakaNetworkServer.FUTURE_MANAGER.register(QUERY, ExamplePackets::query);
    }

    @SubscribePacket
    public static void ping(Ping message, ServerReceiveContext received) {
        received.player().sendSystemMessage(Component.literal(Integer.toString(message.value())));
    }

    public static Answer query(Query message, ServerReceiveContext received) {
        return new Answer(message.value());
    }
}
```

客户端入口发送普通消息和请求。回调的响应由请求类型推断。未连接或超时传入 null，离线清理取消尚未完成的回调。

```java
MisakaNetworkClient.send(new ExamplePackets.Ping(7));
MisakaNetworkClient.FUTURE_MANAGER.send(new ExamplePackets.Query(8), answer -> {
    if (answer != null) System.out.println(answer.value());
});
```

反向 RPC 使用 `clientboundRpc`、客户端的 `FUTURE_MANAGER.register` 和服务端的 `sendRequestToClient`。客户端专用的接收器和钩子在客户端入口注册。

## 监听器与连接

- [NetworkManager](core/src/main/java/org/misaka/api/common/network/NetworkManager.java) 按类注册静态方法，按对象身份注册实例方法。重复注册同一目标不会增加回调。实例的所有者负责在退出时注销。
- `@SubscribePacket` 标注公开类自身声明的公开 `void` 方法。首参是方向明确的具体普通消息，第二参可省略，或使用对应的 `ServerReceiveContext`、`ClientReceiveContext`。继承、桥接和合成方法不参与注册。
- 注册或注销会一次发布整个目标的变更。正在分发的消息沿用原监听列表，嵌套分发和下一次分发读取新列表。
- 普通包在所属游戏线程核对连接并处理可取消事件。客户端的 `S2CPacket.onDecoded` 钩子在普通消息解码后、分发前运行，返回 `true` 会消费该消息。RPC 外层包由请求管理器处理。

## RPC 生命周期

[请求管理器](core/src/main/java/org/misaka/api/common/network/future/AbstractFutureManager.java) 分别登记请求与响应类型。每个 RPC 只能绑定一次，重复绑定会报错并保留原处理器。处理器必须返回具体响应类型的非空实例。

响应须同时匹配序号、连接监听器身份和响应描述。错配或解码失败不会消费等待项。有效响应和超时只会完成一次，超时回调由所属执行器运行。连接断开时按监听器取消等待项，发送失败时移除对应请求。`cancelPending()` 保留处理器，适用于集成服务器退出世界。`clear()` 还会解除绑定，适用于销毁自建管理器。

## 编码、广播和合批

普通包和 RPC 外层在发送时编码为独立字节数组。编解码器只能在调用期间使用传入的缓冲区及切片。广播可为共享同一份数据的接收者复用一次编码，涉及玩家专属视图时要分别构造。

[PlayChannel](core/src/main/java/org/misaka/api/common/network/PlayChannel.java) 在模组事件总线上声明方向、版本和编解码器。可选的客户端通道按玩家调用 `supportedBy(player)`，业务层决定不支持时的行为。

[客户端合批](core/src/main/java/org/misaka/api/common/network/packet/ClientboundBatch.java) 接收已编码的 `S2CPacket`，按顺序立即发送。每批最多 64 条、256 KiB，包含数量与帧长度。接收端先校验整个批次的边界，再逐条处理。未协商、单条或单帧超出批次预算时按原包发送。依赖相邻原版包的实体跟踪声明保留原版 bundle 边界。
