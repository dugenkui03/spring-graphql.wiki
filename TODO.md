#### 已经提交
- https://github.com/spring-projects/spring-graphql/pull/296
- https://github.com/spring-projects/spring-graphql/pull/295

#### 正在进行
batchMethod 支持参数解析器


#### 规划
1. 如果 @Source 被接受，那么 batchMethod 中的 @Source 也应该被接受，因为可能有扩展解析类型可能是 List<Object>；
2. 默认的指令解析器：Query，类名等;
3. batchMethod 参数是否需要验证：
![image](https://user-images.githubusercontent.com/18216266/154828770-3a3e52a1-67b0-4b37-ad97-356c57b8e85c.png)
4. 哪些东西放到 spring graphql 中
![image](https://user-images.githubusercontent.com/18216266/155196492-35faa847-85a9-4b9d-ad1d-322b03bf6ad6.png)
5. 如果有一个空文件/语法错误 的资源，那么所有的资源都会加载失败，是否应该允许忽略，或者自定义加载策略
![image](https://user-images.githubusercontent.com/18216266/155386880-50fcd395-35ef-4776-82c8-05af5b72cc50.png)
6. 要有逆向操作，因为是个接口
![image](https://user-images.githubusercontent.com/18216266/155768728-013eb22a-29a4-4883-90a5-382792c025cf.png)

一个字段呗多次绑定，需要处理这种冲突，参考其他模块处理方式。

这个不是线程安全的，需要new 对象
<img width="720" alt="image" src="https://user-images.githubusercontent.com/18216266/156493735-8057120e-56b9-4c1c-8c7b-0f0997b80804.png">

支持配置异步fetcher
https://docs.spring.io/spring-framework/docs/current/reference/html/web.html#mvc-ann-async

