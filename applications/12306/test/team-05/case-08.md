# 最后一席已锁定，旧订票页仍打开确认框

## 测试方法与设计依据

白盒。[frontend/js/pages-search.js 第 390–400 行](../../frontend/js/pages-search.js#L390-L400)。页面加载时缓存 fares。第 480–491 行的 Place order 只检查缓存，随后打开确认框。用同一账号的两个标签页改变余票，排除跨账号统计差异。

## 需求依据

[REQ-8.3.2](../../requirements/requirements.yaml)

Place order 必须检查库存，售罄席别应直接拒绝，不打开确认框。

[共享约定第 3901 行](../../requirements/requirements.yaml#L3901) 明确每个订票账号各有一张商务座配额。A、B 是同一账号的两个标签页，使用同一份配额。

## 与已有测试的区别

[基线用例](../../test/baseline/REQ-8.3.2.spec.ts)

基线在打开页面时就已售罄的席别上测试。本例让库存从 1 变为 0，保持旧页面不刷新，再用刷新后的同一选择作对照。

## 前置条件

使用全新 12306 副本，在应用目录运行 `py start.py`，打开终端显示的地址。使用课程模拟时间 2026-07-21，测试账号密码均为 `Password123!`。

## 复现步骤

1. 登录 booking_submit_user，进入 Home → My 12306 → Information management → My Passengers → Add new passengers。依次填写 China、Lin Chen、P20268878、2030-12-31、1999-02-20、Male、lin@example.com、13800000043、Adult，点击 Determine。
2. 标签页 A 回首页查询 2026-07-21 Shanghai → Beijing，点 G1001 的 Book。勾选 Lin Chen，选 Business-class seat。确认仅余 1 席，暂不提交。
3. 在同一浏览器复制该页地址到新标签页 B。只选本人 booking_submit_user 和商务座，点 Place order → Confirm。停在锁座倒计时页，不支付、不取消。
4. 回到 A，不刷新，点击 Place order，记录是否出现确认框。如果出现，点击 Confirm。
5. 刷新 A，重新选 Lin Chen 和商务座，再点 Place order。以上操作在 B 的锁座期内完成。

## 预期行为

B 锁定最后一席后，A 两次点击 Place order 都应直接提示无票。

## 实际行为

旧页面打开确认框，直到点击 Confirm 才提示无票。刷新后显示 None left，点击 Place order 即拒绝。数据库只有 B 的一笔订单，缺陷限于前端校验时机。

## 复现证据

三轮独立验证均复现。以下为第二轮截图。

1. [A最初余票](assets/08-1.png)
2. [B已锁座](assets/08-2.png)
3. [A错误进入确认](assets/08-3.png)
4. [最终提交被拒](assets/08-4.png)
5. [刷新后直接拒绝](assets/08-5.png)

### 第三轮复核

旧页面打开确认框，最终提交被拒。刷新后在 Place order 阶段即被拒绝。数据库中仅有一笔未付款订单。 [查看关键画面](assets/08-3.png)
