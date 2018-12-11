### 目录:
1. [快速开始](#快速开始)
1. [模版文件](#模版文件)

# 快速开始
  
1.下载项目  
2.将 src/main/resources/document/jeecf.sql导入数据库，修改配置文件信息，数据库与redis连接信息  
3.启动Application，默认端口8801，用户名：admin,密码：123456 
   
# 模版文件 
模版文件由配置文件config.json与代码生成xml文件组成
### config.json文件
config.json文件主要用于配置代码生成文件文件相对路径，自定固化参数，输出基础目录等
#### 文件格式：  
```
{  
  "module":  [{
      "name":"dict",
      "path":"dict/*.xml",  
      "params" : {
         "version":"1.0"
      }
  }],
  "outBaseDir" : "src/main/java",
  "params" : {
     "author" : "jianyiming"
  }  
}  
```
#### module参数：
1.module 模块，每个module可以有独立的name,path,params  
2.name 模块的名字，用于区分不同模块  
3.path 模块指向的代码生成文件的相对路径，可以是数组["dict/1.xml","dict/2.xml"]，使用spring的
PathMatchingResourcePatternResolver对通配符解析。  
4.params 模块参数，用于当前模块匹配的所有路径代码模版文件。
#### outBaseDir参数:  
outBaseDir 可以为空，生成文件输出的基础路径。  
#### params参数  
用于所有模块匹配的所有路径代码模版文件。
