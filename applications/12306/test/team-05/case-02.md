# 同名同护照重复新增会改写原手机号

## 测试方法与设计依据

白盒。[app.py 第 851–861 行](../../backend/app.py#L851-L861) 在护照已存在且同账户非本人姓名匹配时执行更新并提前返回成功，跳过重复提示。

## 需求依据

[REQ-7.2](../../requirements/requirements.yaml) 规定，重复护照必须报错，拒绝时保留表单。

## 与已有测试的区别

[基线用例](../baseline/REQ-7.2.spec.ts)

基线用不同姓名复用 P20269999。本例保持姓名和护照均相同，用手机号追踪意外写入。

## 前置条件

按[环境说明](README.md)使用独立的初始数据。用课程账号 passenger_manager_user 登录，密码为 Password123!。进入 Home → My 12306 → Information management → My Passengers。初始列表仅有本人。

## 复现步骤

1. 点击 Add new passengers，填写 China、Lin Chen、护照 P20269996、有效期 2030-12-31、出生日期 1999-02-20、Male、lin@example.com、13800000043、Adult，点击 Determine。
2. 确认列表手机号尾号为 43。再次打开新增框，照填相同资料，仅将生日改为 2001-03-04、手机号改为 13800000044。
3. 点击 Determine，观察提示和弹窗，再刷新列表。

## 预期行为

显示 Passport number already exists.，保留弹窗和原记录，手机号仍以 43 结尾。

## 实际行为

弹窗关闭，页面提示 Passenger added successfully.。刷新后原护照对应的手机号以 44 结尾。

## 复现证据

三轮独立验证均复现。以下为第二轮截图。

1. [原记录](assets/02-1.png)
2. [再次填写](assets/02-2.png)
3. [成功提示](assets/02-3.png)
4. [刷新后的手机号](assets/02-4.png)

### 第三轮复核

再次新增后，刷新仍显示手机号 13800000044。 [查看关键画面](assets/02-4.png)
