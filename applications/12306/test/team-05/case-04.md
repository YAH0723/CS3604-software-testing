# 邮箱域名含连续句点仍可新增乘车人

## 测试方法与设计依据

黑盒。保留用户名、@ 和域名后缀，仅在域名中引入空标签。

## 需求依据

[REQ-7.2](../../requirements/requirements.yaml) 规定，邮箱格式错误时应提示 Invalid email address format.，保留表单且不新增记录。

## 与已有测试的区别

[基线用例](../baseline/REQ-7.2.spec.ts)

基线输入 invalid-email，缺少 @。本例具备常见分隔符，但 bad 与 example 之间存在空域名标签。

## 前置条件

按[环境说明](README.md)使用独立的初始数据。用课程账号 passenger_manager_user 登录，密码为 Password123!。进入 Home → My 12306 → Information management → My Passengers。初始列表仅有本人。

## 复现步骤

1. 点击 Add new passengers，填写 China、Lin Chen、护照 P20269996、有效期 2030-12-31、出生日期 1999-02-20、Male、lin@bad..example、13800000043、Adult，点击 Determine。
2. 观察弹窗、提示和列表，刷新后检查 P20269996。

## 预期行为

拒绝该地址，显示规定的格式错误，列表中没有新护照。

## 实际行为

页面提示新增成功并关闭弹窗，刷新后仍能找到 P20269996。

## 复现证据

三轮独立验证均复现。以下为第二轮截图。

1. [邮箱输入](assets/04-1.png)
2. [新增成功](assets/04-2.png)
3. [刷新后](assets/04-3.png)

### 第三轮复核

提交后新增成功，刷新后仍有 P20269996。只读核对 SQLite，邮箱为 lin@bad..example。 [查看关键画面](assets/04-2.png)
