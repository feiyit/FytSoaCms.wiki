> ## 打开FytSoa.Web项目下面的appsetting.json
> 
> 
> 修改Login节点
> 
>       "Login": {
>           "Authorize": "Session", //如果这里是Redis下面的Cache里面的IsUseRedis要为true
>           "SaveType": "Session", //Session 关闭浏览器需要重新登录，  Cookie  需要读取下面的过期时间
>           "ExpiresHours": 15, //过期小时
>           "Count": 6, //超过设定值次数账号密码输入错误，则延时登录
>           "DelayMinute": 5 //超过次数，延时分钟数
>       }
> Authorize默认是Session，保存方式为MemoryCache缓存，如果修改为Redis，把Session换成Redis即可，但是要配置下面的Redis链接方式  
> SaveType节点保存用户登录的方式，分别是Session和Cookie，Cookie模式下要读取下面3个节点    
> 注：修改后，一定要 **重新生成解决方案** ，并不是 **生成** 