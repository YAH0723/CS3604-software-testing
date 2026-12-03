# 退票成功后关闭弹窗仍显示已支付和退票按钮

## 测试方法与设计依据

白盒。[pages-personal.js 第 236–244 行](../../frontend/js/pages-personal.js#L236-L244) 仅更新弹窗并清空缓存，未重绘行程列表。对比关闭弹窗与刷新两条路径。

## 需求依据

[REQ-5.5](../../requirements/requirements.yaml) 规定，退票成功后订单变为 refunded。结合 REQ-5.4.2 的待出行分类和当前结果展示约束，已退款订单不应继续显示为可退的 Paid 订单。

需求明确规定退票后的订单状态，未单列关闭弹窗时的刷新动作。本例检查页面是否仍将已退订单展示为可退。

## 与已有测试的区别

[基线用例](../baseline/REQ-5.5.spec.ts)

基线直接点击 View History orders 并刷新历史页。本例留在原列表，检查退票后的即时状态。

## 前置条件

按[环境说明](README.md)使用独立的初始数据。用课程账号 orders_refund_user 和密码 Password123! 登录。使用初始数据，在模拟时间 2026-07-21 当天完成操作。

## 复现步骤

1. 从 Home 查询 Shanghai 到 Beijing，日期选 2026-07-22，在 G2002 行点击 Book。
2. 勾选本人 orders_refund_user，选 Business-class seat，依次点击 Place order、Confirm、Pay，等待 Payment successful.。
3. 进入 Home → My 12306 → Order center → Ticket orders → Upcoming trips，确认 G2002 显示 Paid。
4. 在 G2002 行点击 Refund，再点击 Confirm refund。等待 Refund successful。
5. 点击弹窗外的遮罩关闭弹窗，留在 Upcoming trips，记录该行状态。随后刷新同一页。

## 预期行为

关闭弹窗后，原列表不应继续把该订单标为 Paid 并提供 Refund。

## 实际行为

关闭后 G2002 仍显示 Paid 和 Refund。刷新同一页后订单消失。证据仅表明列表过期，未发现重复退款。

## 复现证据

三轮独立验证均复现。以下为第二轮截图。

1. [付款后](assets/06-1.png)
2. [退票成功](assets/06-2.png)
3. [关闭弹窗后](assets/06-3.png)
4. [刷新后](assets/06-4.png)

### 第三轮复核

关闭成功弹窗后仍有 Paid 和 Refund，刷新后该行消失。SQLite 中订单已为 refunded。 [查看关键画面](assets/06-round3.png)
