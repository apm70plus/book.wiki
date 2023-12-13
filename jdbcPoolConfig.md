## 一、HikariPC 连接池优化配置 

1. connectionTimeout  
客户端等待从池中获取连接的最大时长，超过时长则抛出SQLException，缺省 30000ms  
**最佳实践**：不设置，保持默认30秒配置
1. idleTimeout  
连接在池中的最大空闲时间，超过该时间且minimumIdle（最小空闲连接数）生效时，会驱逐超出minimumIdle数量的空闲连接  
**最佳实践**：不设置，保持连接池固定连接
1. keepaliveTime  
跟数据库保持心跳连接。定期对空闲连接检查连接的有效性。该时间设置要比maxLifetime小。缺省0，不开启  
**最佳实践**：建议开启，设置为60000ms，每分钟检测一次