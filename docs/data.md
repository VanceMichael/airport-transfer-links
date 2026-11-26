# 合成资料字典

`fixtures/records.json` 是记录数组。`id` 全局唯一，`kind` 是类型，`links` 指向本资料集内的记录。身份按稳定ID判断，不能以名称替代。日期采用ISO 8601；带时区的时间按实际时刻比较。输入可继续新增，样例数量不是产品容量。

## 业务含义

- `flight`：id是运行航段身份；航班号、日期及机场不能单独作为持久主键。
- `bag-scan`：同件序号递增，旧序号补传不替代较新事实。
- `surface-transfer`：不同机场需要地面移动时间和到达机场接续时间；同机场用该场connectionMinutes。
- `transport`：未登机旅客行李禁止随原客运航段起飞，授权人员可以将其改为后送，不能靠猜测登机。

## 记录与字段

- `airport`：示例ID为 `station-old`；业务字段 `code`, `connectionMinutes`。
- `surface-transfer`：示例ID为 `transfer`；业务字段 `minutes`。
- `cutover`：示例ID为 `cutover`；业务字段 `at`。
- `flight`：示例ID为 `flight-a`；业务字段 `carrier`, `number`, `arriveAt`, `revision`, `seats`, `departAt`。
- `traveller-group`：示例ID为 `group-a`；业务字段 `allowSplit`, `members`。
- `traveller`：示例ID为 `p-a`；业务字段 `ticket`, `channel`。
- `bag`：示例ID为 `bag-a`；业务字段 `tag`。
- `incoming-schedule`：示例ID为 `schedule-2`；业务字段 `revision`, `arriveAt`。
- `incoming-bag-scan`：示例ID为 `load-a`；业务字段 `operation`, `sequence`。

`incoming-`类型及申请、提议记录只是可提交的输入事实，不表示已受理、已签认或已执行。对事实的审核、权限控制和业务后果没有在联调程序里实现。

承运方结果可按旅客逐项接受；行李动作结果含实作时间，不以HTTP接收时间代替。

`fixtures/actors.json` 的token只供本地演练。应用应从已验证身份取得权限，不能信任请求自行声明的角色。

身份中的 subjectId 表示该账号代表的业务主体：个人角色代表本人，企业或机构角色代表相应机构；志愿者及行李操作员代表其获授权站点。organisation 是所属机构，不代替个人、学校、采购组或站点的访问范围。账号的实际动作权限仍按其角色及业务关系判断。所有身份均为本地合成账号。

ticketed-itinerary 记录渠道提交的原出票行程，flightIds 为有序航段，travellerIds 为持票旅客。seatState 表示渠道提交时已确认的座位事实，不代表后续动态变更后的接续仍可履行。
