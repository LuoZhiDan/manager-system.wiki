
# angular/ui-router实现按需加载
## 核心点
1. angular在bootstrap中使用controller/service无法注入
1. 依赖注入必须在页面加载完成之前完成

***

## 实现方案
### oclazyload方式
``