# 用订单上显示的完整乘车人姓名查询被拒绝

## 测试方法与设计依据

白盒。[pages-personal.js 第 265–269 行](../../frontend/js/pages-personal.js#L265-L269) 的字符检查排除了下划线，在提交查询前返回。用预置本人姓名构造对照。

## 需求依据

[REQ-5.4.3](../../requirements/requirements.yaml) 规定，Upcoming trips 支持按订票日期和乘车人姓名组合模糊查询。完整姓名也应匹配自身。

需求未列出允许的字符集。本例依据订单本身显示的乘车人姓名判断。

## 与已有测试的区别

[基线用例](../baseline/REQ-5.4.3.spec.ts)

基线检查日期、无匹配词和非法输入 ***。本例固定日期和订单，比较姓名片段与列表原样显示的完整姓名。

## 前置条件

按[环境说明](README.md)使用独立的初始数据。用课程账号 orders_refund_user 和密码 Password123! 登录。使用初始数据，在模拟时间 2026-07-21 当天完成操作。

## 复现步骤

1. 从 Home 查询 Shanghai 到 Beijing，日期选 2026-07-22，在 G2002 行点击 Book。
2. 勾选本人 orders_refund_user，选 Business-class seat，依次点击 Place order、Confirm、Pay，等待 Payment successful.。
3. 进入 Home → My 12306 → Order center → Ticket orders → Upcoming trips，确认 G2002 显示 Paid。
4. 选择 Search by booking date，Start date 和 End date 均填 2026-07-21。关键词填 refund，点击 Search，确认有 G2002。
5. 只把关键词替换为订单乘车人栏中的 orders_refund_user，再点击 Search。

## 预期行为

两次都应匹配该订单，完整姓名不应触发非法条件提示。

## 实际行为

片段查询正常。完整姓名触发 Please enter a valid search condition.。下方仍是上次结果，不能据此判定本次查询成功。

## 复现证据

三轮独立验证均复现。以下为第二轮截图。

1. [片段查询](assets/05-1.png)
2. [完整姓名被拒](assets/05-2.png)

### 第三轮复核

姓名片段 refund 可查询，完整姓名 orders_refund_user 触发非法条件提示。 [查看关键画面](assets/05-round3.png)
