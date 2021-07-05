# Docker Security

https://www.infoq.cn/article/DZTt1g4rvzlQ7f5OhiNC?utm_source=related_read_bottom&utm_medium=article
今天看了InfoQ 上面这篇文章，自己也是因为大家都用docker 而开始用docker了。看到那么多可能有问题的镜像，细思极恐。Mark一下，慢慢积累一下安全方面的知识。

搬运：

> 第一，权限隔离，实行细粒度的访问控制；

> 第二，使用镜像扫描工具，动态更新漏洞库，实时监控和发现镜像漏洞；

> 第三，建立完备的仓库操作审计；

> 第四，实行镜像签名；

> 第五，镜像最小化；

> 第六，使用可信的容器镜像，绝不从不可信的公开仓库中下载镜像；

> 第七，规范化镜像构建：不要泄露敏感信息（证书密钥、密码、认证 token 等），COPY 比 ADD 更安全，当 COPY 嵌套目录时注意其中的敏感信息，使用 linter 工具提高 dockerfile 质量。

---
[https://www.infoq.cn/article/QQYuiOLc8xR2zzvdQowb](https://www.infoq.cn/article/QQYuiOLc8xR2zzvdQowb "https://www.infoq.cn/article/qqyuiolc8xr2zzvdqowb") 
因为自己也在做数据迁移的工作，看到这篇文章感觉不懂安全去做数据库，运维相关的工作风险好大，搞不好就让自己和公司“出名”了。。。