### 目录:
1. [快速开始](#快速开始)
2. [基础配置](#基础配置)
3. [权限控制](#权限控制)
4. [代码数据](#代码数据)
5. [代码生成](#代码生成)
6. [模版文件](#模版文件)  
6.1 [config.json文件](#configjson文件)  
6.2 [rule.json文件](#rulejson文件)  
6.3 [代码生成模版文件](#代码生成模版文件)  
7. [模版参数引用](#模版参数引用)  
7.1 [基础参数引用](#基础参数引用)  
7.2 [工具参数引用](#工具参数引用)  
7.3 [cofig参数引用](#cofig参数引用)  
7.4 [表参数引用](#表参数引用)  

# 快速开始  
1.下载项目  
2.将 src/main/resources/document/jeecf.sql导入数据库，修改配置文件信息，数据库与redis连接信息  
3.启动Application，默认端口8801，用户名：admin,密码：123456  
# 基础配置
1.菜单，通过配置菜单添加需要新要的新的页面,基于权限判断用户是否拥有该菜单  
2.命名空间，命名空间决定数据的隔离，通过命名空间可以对数据进行分组，基于权限判断用户是否拥有该命名空间  
3.数据库连接，通过配置数据库连接方法，读取数据库表信息，基于权限判断用户是否拥有该数据库连接  
4.组织结构，根据定义的机构，部门，组等对用户进行划分
# 权限控制
1.一个用户有多个角色，一个角色有多个权限  
2.规定以base结尾的权限，拥有edit，view结尾的两种权限  
3.规定edit,view结尾为原子权限  
4.如果选中原子权限，则相对应的base权限不起作用
# 代码数据
1.数据字典，配置数据字典数据用做代码生成时使用，不同命名空间的数据字典数据不互通  
2.表组字典，表组字典主要用于对业务表进行分组，执行多表策略，以命名空间和数据连接源做数据隔离
# 代码生成
1.可以在数表配置中配置模版生成中的数据表  
2.可以在模版参数中配置模版生成中的参数项  
3.在模版生成中上传模版文件，支持zip文件格式，在列表页中选择模版，点击代码生成，填写参数，提交生成代码  
# 模版文件 
模版文件由配置文件config.json ，rule.json,代码生成xml文件组成
### config.json文件
config.json文件主要用于配置代码生成文件文件相对路径，自定固化参数，输出基础目录等
#### 文件格式：  
```
{  
  "module":  [{
      "name":"dict",
      "path":"dict/*.xml",  
      "rule":"default",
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
4.rule 规则参数，可以为空，默认为default，指向rule.json文件中配置的规则名称
5.params 模块参数，用于当前模块匹配的所有路径代码模版文件。
#### outBaseDir参数:  
outBaseDir 可以为空，生成文件输出的基础路径。  
#### params参数  
用于所有模块匹配的所有路径代码模版文件。  
### rule.json文件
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
3.页面定义的模版参数 ${*}  
### 工具参数引用
#### ObjectTools工具
##### 1.``${ObjectTools.toJsonString(Object)}`` 将实体转成json参数
##### 2.``${ObjectTools.groups(String,String ...)}`` 第一个参数需分组的json数据，第二个参数要分组的key，可多个。返回分组后的json数组，数据格式为分组的key对应的value，增加了_count（组的节点数），_nodes（该组的所有节点）
### cofig参数引用)
1.params参数  ``<#assign params="${params}"?eval />``  
2.module params参数 ``<#assign moduleParams="${moduleParams}"?eval />``
### 表参数引用  
使用${}获取  
0.<#assign params="${data}"?eval />,表数据  
1.table,业务表实体  
2.table.name,业务表名称  
3.table.comment,业务表注释  
4.table.parentTableFk,父表外键名称  
5.table.parent,父表实体  
6.table.capitalizeClassName,首字母大写类名  
7.table.uncapitalizeClassName,首字母小写类名  
8.table.queryColumns,获取查询字段  
9.table.insertColumns,获取插入字段  
10.table.updateColumns,获取编辑字段  
11.table.listColumns,获取列表字段  
12.table.intervalColumns,获取区间字段  
13.table.closeIntervalColumns,获取闭区间字段  
14.table.openIntervalColumns,获取开区间字段  
15.table.childList,获取字表  
16.table.genTableColumns,获取表字段实体列表，下面以tableColumn表示字段实体  
17.tableColumn.name,字段名称  
18.tableColumn.isNull,是否为空，0为空，1非空  
19.tableColumn.sort,字段循序  
20.tableColumn.isKey,是否是主键  
21.tableColumn.comment,字段注释  
22.tableColumn.jdbcType,获取jdbc类型  
23.tableColumn.type,获取类型  
24.tableColumn.formType,获取form表单类型  
25.tableColumn.field,获取属性  
26.tableColumn.queryType,获取搜索类型  
27.tableColumn.isInsert,是否插入字段  
28.tableColumn.isEdit,是否编辑字段  
29.tableColumn.isList,是否列表字段  
30.tableColumn.isQuery,是否查询字段  
31.tableColumn.simpleType,获取简写类型  
32.tableColumn.simpleJdbcType,获取简写jdbc类型  
33.tableColumn.simpleField,获取简写属性  
34.tableColumn.dataLength,获取jdbc属性最大长度  
#### java语言 simpleType与jdbcType 对应关系  
String --> varchar,text  
Integer --> integer,int,tinyint  
Long --> bigint  
Date --> date,datetime,timestamp  
BigDecimal --> decimal  
#### go语言 simpleType与jdbcType对应关系  
string --> varchar,text  
int64 --> bigint  
int32 --> integer,int  
int8 --> tinyint  
float64 --> double,decimal  
Time --> date,datetime,timestamp  
#### queryType语义对应关系  
0 --> "="  
1 --> "!="  
2 --> "> or <"  
3 --> ">= or <="  
4 --> "like"  
5 --> "like%"  
#### formType语义对应关系  
0 --> 文本框  
1 --> 文本域  
2 --> 数字框  
3 --> 时间框  
4 --> 下拉框  
5 --> 表格下拉框
