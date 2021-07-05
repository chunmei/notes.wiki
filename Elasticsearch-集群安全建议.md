继续搬运 https://www.infoq.cn/article/KYsh0mrj4-LxPMbS3Zmt?utm_source=related_read_bottom&utm_medium=article：

> 1）服务器必须要有防火墙，不能随意对外开放端口；

> 2）Elasticsearch 集群的端口包括 TCP 和 HTTP，都不能暴露在公网；

> 3）Elasticsearch 集群禁用批量删除索引功能；

> 4）Elasticsearch 中保存的数据要做基本的脱敏处理；

> 5）加强监控和告警，能够在安全事件发生的第一时间感知并启动紧急预案，将损失降到最低 。

>如果是在没有任何保护措施下造成的数据泄露，那么要在第一时间尽快恢复服务；如果泄露原因是 Elasticsearch 宿主服务器安全性太低，那么第一时间要为服务器做安全加固，比如开启防火墙，拒绝非授权端口的访问，修改 root 密码，禁用密码直接登录服务器，而是通过 SSH KEY 来登录等；如果发生了极端情况，泄露的数据包含用户账号信息，那么要在第一时间通知用户修改密码，甚至在登录模块强制用户重置密码后才可登录。