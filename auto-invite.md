## 现已全部增加 Actions 自动化处理。

### 步骤
1. 申请人新开 issue 提交申请。
2. 管理人员人工审核申请人资格。
   - 用户名、头像正常
   - 非僵尸用户
3. 管理人员检查 issue 格式。邮箱格式正确，申请 pets 格式正确。若格式不符，更正格式。如下图：

![](https://user-images.githubusercontent.com/29775873/98193446-32839780-1f58-11eb-8cf1-e66a37e65981.png)

- 格式要求：
  - email：英文冒号后加空格，加邮箱
  - pets：数字后加英文句号，加 pet 英文简称

> PS：当申请人填写信息无法辨认时，可增加 `need accurate info` label。系统自动评论提醒申请人。

4. 确保格式正确后，增加 `auto invited` label。系统自动发送邀请，并评论提醒申请人。如下图：

![](https://user-images.githubusercontent.com/29775873/98194170-b2f6c800-1f59-11eb-8181-919b049d8977.png)

### ref:

- https://github.com/zoo-js/zoo/issues/48
- https://github.com/zoo-js/zoo/issues/50
- https://github.com/zoo-js/zoo/issues/51
- https://github.com/zoo-js/zoo/issues/54