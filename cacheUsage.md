缓存可以极大的降低请求的耗时，从而提升系统的吞吐能力，是性能优化最常用的手段之一。  
常用的缓存策略有三种：  
- Cache Aside
- Read/Write Through
- Write Behind Caching

## Cache Aside（旁路缓存）

Cache Aside 是比较常用的缓存策略，读写数据遵循下面的原则：
- 写数据时，不更新缓存，而是删除缓存中的数据  
- 读数据时，缓存中没有，就从数据库中读取数据，更新到缓存中去  

![cache-aside](images/cache-aside.png)

- 应用场景：  
适用于读多写少的业务场景，且允许短时间内的数据不一致。  

- 避坑儿指南  
旁路缓存策略，可以大大减少缓存和数据库数据不一致的问题，但是极端情况下，仍然存在数据不一致的可能性。所以建议对缓存设置时效性，保证数据的最终一致性。  
如果对一致性有严格的要求，可以考虑加分布式锁。  

![cache-aside](images/cache-aside-lock.png)
[cache-aside-lock](images/cache-aside-lock.png)

## Read/Write Through（读写委托）
在 Cache Aside 模式中，`应用代码` 需要维护两个数据源头：`缓存` 和 `数据库`。  

在Read/Write Through模式中，`应用代码` 无需管理缓存和数据库，只需要将缓存和数据库的同步委托给缓存提供者 `Cache Provider`即可。  
- Cache Provider 是`通用抽象缓存层`，封装缓存和数据库操作，对外只暴露读、写接口，优点是调用方与业务解耦。  

- Read-Through 模式  
![Read-Through](images/Read-Through.jpg)  
如图，应用程序只需要与Cache Provider交互，不用关心是从缓存取还是数据库，也不用关心跟数据库交互的业务逻辑。

- Write-Through 模式  
![Write-Through](images/Write-Through.png)

- 应用场景：  
适用于读多写少的业务场景。缓存的读写流程与Cache Aside十分相似，根本区别在于：抽出了 `通用抽象缓存层` （委托代理层） ，让缓存使用方与业务解耦。

- 避坑儿指南  
极端情况下，并发的写操作仍然存在数据不一致的可能性。所以建议对缓存设置时效性，保证数据的最终一致性。  
如果对一致性有严格的要求，可以考虑加分布式锁。

## Write behind（延迟写入）
应用程序更新数据时只更新缓存， Cache Provider每隔一段时间将数据刷新到数据库中。

- Write behind 模式  
![Write-Behind](images/Write-Behind.jpg)

- 应用场景：
适用于读写操作频繁的业务场景，缓存策略里唯一能极大提高写性能的方案。  

- 避坑儿指南  
缓存和数据库不是强一致性，对一致性要求高的系统慎重考虑。


## 编码实践

基于spring cache 实现 Cache Aside 模式

- maven依赖  
```
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-cache</artifactId>
		</dependency>
```

- 缓存配置  

```

```

