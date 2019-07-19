> ## 打开FytSoa.Web项目下面的appsetting.json
> 
> 
> 修改Cache节点
> 
>       "Cache": {
>           "Configuration": "localhost,defaultDatabase=8,poolsize=10" //Redis连接信息
>       }
> 修改Configuration节点信息即可  
> 注：修改后，一定要 **重新生成解决方案** ，并不是 **生成** 