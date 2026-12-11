# PPT 资源失败后的同步恢复

本次接入使用 Bridge `3b2290de334398083d9d9c161581f2d15369ba41` 和正式版 `@netless/app-slide@0.2.112`。SDK 的资源文件与 `carrot.yml` 固定到同一份 Bridge。

## 接收失败通知

通过 `WhiteSdk.setSlideListener` 注册 `SlideListener`，重写扩展回调：

```java
@Override
public void onSlideResourceMaxRetries(String url, String message,
        String appId, String slideId, Integer pageIndex, Boolean isPreload) {
    if (!Boolean.FALSE.equals(isPreload) || appId == null || slideId == null) {
        return;
    }
    // 业务展示提示框，并为这个提示保存同一次通知中的 appId、slideId。
}
```

- `appId` 是 PPT 窗口 ID，不是白板应用的 App Identifier。
- `slideId` 是该窗口中的 Slide 实例 ID。
- `pageIndex` 从 1 开始；没有关联页面时可以为 `null`。
- `isPreload=true` 表示预加载失败；当前页失败使用 `false`。
- 上下文不可用时允许为空。已有两个参数的回调仍能通过默认重载收到通知。

## 从业务提示框恢复

用户确认恢复后，用原房间的 `Room` 和保存的两个 ID 调用：

```java
room.recoverSlideSync(appId, slideId, new Promise<Void>() {
    @Override
    public void then(Void ignored) {
        // 本次同步恢复已完成。
    }

    @Override
    public void catchEx(SDKError error) {
        String code = error.getCode();
        // 按返回码处理当前提示框或稍后重试。
    }
});
```

业务拥有提示框和确认时机。恢复调用可以发生在通知回调结束以后；SDK 根据当前有效同步目标处理恢复期间收到的翻页。只读学生恢复时保持只读。

常见返回码：

| code | 业务处理 |
| --- | --- |
| `SLIDE_SYNC_RECOVERY_NOT_READY` | 房间、窗口或 Slide 尚未完成初始化。等待入房或初始化完成后，由业务再次请求；SDK 不会自动补发这次调用。 |
| `SLIDE_SYNC_RECOVERY_INSTANCE_INVALIDATED` | 原窗口、原实例或该次初始化已失效，结束这个实例的恢复提示。 |
| `SLIDE_SYNC_RECOVERY_CANCELLED` | 当前恢复被更新的目标取代；后续翻页由同步流程处理。 |
| `RESOURCE_ERROR` | 恢复过程中资源再次失败，业务可继续提供手动重试。 |

完整结果以 `SDKError.getCode()` 返回的 Bridge 字符串错误码为准。

## 验证

本次固定 Native 源码和实际安装包的验证记录见 [真机验收记录](validation/slide-sync-recovery-3b2290d.json)。
