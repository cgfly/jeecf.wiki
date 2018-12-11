### 目录:
1. [快速开始](#快速开始)
2. [模版文件](#模版文件)  
2.1 [config.json文件](#configjson文件)  
2.2 [代码生成模版文件](#代码生成模版文件)  
3. [模版参数引用](#模版参数引用)  
3.1 [基础参数引用](#基础参数引用)  
3.2 [工具参数引用](#工具参数引用)  
3.3 [cofig参数引用](#cofig参数引用)  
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
### 代码生成模版文件
用于具体的代码生成的格式定义
#### 文件格式：
```  
<?xml version="1.0" encoding="utf-8"?>
<template>
	<name>dict</name>
	<filePath>${packageName}</filePath>
	<fileName>DictEnumUtils.java</fileName>
	<content><![CDATA[

	]]></content>
</template>
```
#### 参数说明：  
1.name:模版名称  
2.filePath:生成路径与config的outBaseDir连用  
3.content 代码生成的具体内容，使用freemarket解析
# 模版参数引用
### 基础参数引用
1.当前时间 ${nowDate}  
2.当前命名空间id ${namespace}  
3.页面定义模版参数 ${*}  
### 工具参数引用
#### ObjectTools工具
##### 1.``${ObjectTools.toJsonString(Object)}`` 将实体转成json参数
##### 2.``${ObjectTools.groups(String,String ...)}`` 第一个参数需分组的json数据，第二个参数要分组的key，可多个。返回分组后的json数组，数据格式为分组的key对应的value，增加了_count（组的节点数），_nodes（该组的所有节点）
### cofig参数引用)
1.params参数  ``<#assign params="${params}"?eval />``  
2.module params参数 ``<#assign moduleParams="${moduleParams}"?eval />``

