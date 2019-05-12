### 目录:
1. [快速开始](#快速开始)
2. [基础配置](#基础配置)
3. [权限控制](#权限控制)
4. [代码数据](#代码数据)
5. [代码生成](#代码生成)  
5.1 [基本功能](#基本功能)   
5.2 [规则策略](#规则策略)   
6. [模版文件](#模版文件)  
6.1 [config.json文件](#configjson文件)  
6.2 [rule.json文件](#rulejson文件)  
6.3 [代码生成模版文件](#代码生成模版文件)  
6.4 [描述文件](#描述文件) 
7. [模版参数引用](#模版参数引用)  
7.1 [基础参数引用](#基础参数引用)  
7.2 [工具参数引用](#工具参数引用)  
7.3 [cofig参数引用](#cofig参数引用)  
7.4 [表参数引用](#表参数引用)  
7.5 [表数据参数引用 ](#表数据参数引用)
8. [wiki](#wiki)
9. [功能扩展](#功能扩展)  
9.1 [插件服务](#插件服务)  
9.2 [虚表配置](#虚表配置)  
# 快速开始   
1.下载项目  
2.将 dist/sql/jeecf.sql导入数据库，修改配置文件信息，数据库与redis连接信息 。
3.启动Application，默认端口8801，用户名：admin,密码：123456  
4.例子模版文件在 dist/example-tmpl文件夹下  
5.插件模版文件在 dist/example-plugin文件夹下  
6.基于docker-compose启动，jeecf-parent/docker-compose 文件夹下  
7.命令行客户端项目地址:https://github.com/cgfly/jeecf-cli  
# 基础配置
* 菜单，通过配置菜单添加需要新要的新的页面,基于权限判断用户是否拥有该菜单  
* 命名空间，命名空间决定数据的隔离，通过命名空间可以对数据进行分组，基于权限判断用户是否拥有该命名空间  
* 数据库连接，通过配置数据库连接方法，读取数据库表信息，基于权限判断用户是否拥有该数据库连接  
* 组织结构，根据定义的机构，部门，组等对用户进行划分
# 权限控制
* 一个用户有多个角色，一个角色有多个权限  
* 规定以base结尾的权限，拥有edit，view结尾的两种权限  
* 规定edit,view结尾为原子权限  
* 如果选中原子权限，则相对应的base权限不起作用
# 代码数据
* 数据字典，配置数据字典数据用做代码生成时使用，不同命名空间的数据字典数据不互通   
* 表组字典，表组字典主要用于对业务表进行分组，执行多表策略，以命名空间和数据连接源做数据隔离  
* 树组字典，树组字典用于提供树型结构数据支持，不同命名空间的树组字典数据不互通  
# 代码生成
### 基本功能
* 可以在数表配置中配置模版生成中的数据表  
* 可以在模版参数中配置模版生成中的参数项  
* 在模版生成中上传模版文件，支持zip文件格式，在列表页中选择模版，点击代码生成，填写参数，提交生成代码  
### 规则策略
规则策略定义模版文件引用表参数和表数据参数的方式，可通过rule.json文件配置，分为以下四种模式：  
* 单表模式，默认模式，只获取表参数  
* 单表单数据模式，获取表参数和表数据参数  
* 单表多数据模式，根据表字段对数据分组，生成单个模版的多个复制模版代码，每个复制模版对应一组表数据参数
* 多表单数据模式，根据表字段查询多张表，生成单个模版的多个复制模版代码，每个复制模版对应一个表参数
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
      "match":"sys_*",
      "params" : {
         "version":"1.0"
      }
  }],
  "distribution":{
     "active":true,
     "strategy": "like",
     "type": "cure",
     "field" : "tableName"
  },
  "outBaseDir" : "src/main/java",
  "params" : {
     "author" : "jianyiming"
  }  
}  
```
#### distribution参数：
* distribution 模块，当开启查询数据时，为各模块分发数据的总体配置  
* active 默认false，是否开启分发模式  
* strategy 分发策略
  1. 当为like时，*号模糊匹配
  2. 当为regex时，使用java正则  
* type 分发类型  
  1. param，通过动态参数设置属性，为默认值
  2. cure，固化属性参数
* field 分发属性
  1. 当type为param时，field 代码生成时，模版参数的属性
  2. 当type为cure时， field 为当前填写的属性  
#### module参数：
* module 模块，每个module可以有独立的name,path,params  
* name 模块的名字，用于区分不同模块  
* path 模块指向的代码生成文件的相对路径，可以是数组["dict/1.xml","dict/2.xml"]，使用spring的
PathMatchingResourcePatternResolver对通配符解析。  
* rule 规则参数，可以为空，默认为default，指向rule.json文件中配置的规则名称
* params 模块参数，用于当前模块匹配的所有路径代码模版文件。
* match 模块参数，当开启分发时，当前模块匹配数据的规则
#### outBaseDir参数:  
outBaseDir 可以为空，生成文件输出的基础路径。  
#### params参数  
用于所有模块匹配的所有路径代码模版文件。  
### rule.json文件
rule配置用于定义代码生成的规则策略
#### 文件格式： 
```  
[{
   "name" : "default", 
   "data" : false
},{
  "name" : "rule",
  "data" : true, 
  "filter": [{
      "strategy" : "namespace",
      "type":"param"
  },{
      "strategy" : "value",
      "field" : "filterValueField",
      "value" : "filterValue"
  }],
  "strategy":{
      "name":"many_table",
      "field":"manyField"
  }
}]
```  
#### 参数说明： 
* name 规则名称
* data 是否获取表数据，默认为false
* filter 用于数据过滤，data为true时生效
* filter.strategy 过滤数据策略
  1. namespace，获取当前命名空间数据，为默认值
  2. user，获取当前用户数据
  3. value，自定义过滤属性
* filter.type 过滤数据类型
  1. param，通过动态参数设置属性，为默认值
  2. cure，固化属性参数
* filter.field 过滤属性类型
  1. 当type为param时，filter.field 代码生成时，模版参数的属性
  2. 当type为cure时， filter.field 为当前填写的属性
* filter.value 过滤值，读取代码生成时，模版参数的属性值
* strategy 策略，可为空，配置模块要执行的策略，data为true时生效
* strategy.name 策略名称
  1. many_table 根据表进行分组，多表单数据模式 (支持单strategy.field，field作为表字段)    
  2. group_data 根据数据进行分组，单表多数据模式 (支持多strategy.field，field作为分组字段)  
  3. tree_data 将数据转成树型json数据 (不支持strategy.field)   
* strategy.type 策略类型
  1. param，通过动态参数设置属性，为默认值
  2. cure，固化属性参数
* strategy.field 策略属性，多个用,号隔开
  1. 当type为param时，strategy.field 代码生成时，模版参数的属性
  2. 当type为cure时， strategy.field 为当前填写的属性  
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
* name:模版名称  
* filePath:生成路径与config的outBaseDir连用  
* content 代码生成的具体内容，使用freemarket解析
### 描述文件
建议添加描述文件来说明模版用途
# 模版参数引用
### 基础参数引用
* 当前时间 ${nowDate}  
* 当前命名空间id ${namespace}  
* 当前账号名 ${username}    
* 页面定义的模版参数 ${*}  
### 工具参数引用
#### ObjectTools工具
* ``${ObjectTools.toJsonString(Object)}`` 将实体转成json参数
* ``${ObjectTools.groups(String,String ...)}`` 第一个参数需分组的json数据，第二个参数要分组的key，可多个。返回分组后的json数组，数据格式为分组的key对应的value，增加了_count（组的节点数），_nodes（该组的所有节点）
### cofig参数引用)
1.params参数  ``<#assign params="${params}"?eval />``  
1.name参数  ``${moduleName}``     
2.module params参数 ``<#assign moduleParams="${moduleParams}"?eval />``
### 表参数引用  
使用${}获取  
* table,业务表实体  
* table.name,业务表名称  
* table.comment,业务表注释  
* table.parentTableFk,父表外键名称  
* table.parent,父表实体  
* table.capitalizeClassName,首字母大写类名  
* table.uncapitalizeClassName,首字母小写类名  
* table.queryColumns,获取查询字段  
* table.insertColumns,获取插入字段  
* table.updateColumns,获取编辑字段  
* table.listColumns,获取列表字段  
* table.intervalColumns,获取区间字段  
* table.closeIntervalColumns,获取闭区间字段  
* table.openIntervalColumns,获取开区间字段  
* table.childList,获取字表  
* table.genTableColumns,获取表字段实体列表，下面以tableColumn表示字段实体  
* tableColumn.name,字段名称  
* tableColumn.isNull,是否为空，0为空，1非空  
* tableColumn.sort,字段循序  
* tableColumn.isKey,是否是主键  
* tableColumn.comment,字段注释  
* tableColumn.jdbcType,获取jdbc类型  
* tableColumn.formType,获取form表单类型  
* tableColumn.field,获取属性  
* tableColumn.queryType,获取搜索类型  
* tableColumn.isInsert,是否插入字段  
* tableColumn.isEdit,是否编辑字段  
* tableColumn.isList,是否列表字段  
* tableColumn.isQuery,是否查询字段  
* tableColumn.simpleJdbcType,获取简写jdbc类型  
* tableColumn.jdbcDataLength,获取jdbc类型整型长度 
* tableColumn.jdbcDataFloatLength,获取jdbc类型浮点型长度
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
### 表数据参数引用  
#### 单表数据  
* <#assign jsonData="${data}"?eval />  表数据     
#### 单表多数据
* ${data._name} 分组的第一个字段
* ${data.*} *匹配分组字段名称
* ${data._count} 当前组的数量
* <#assign nodeData="${data._nodes}"?eval />  当前表数据，所有参数
#### 树表数据
* <#assign jsonData="${data}"?eval />  表数据  
* ${jsonData._childs} 获取所有子节点数据
# wiki
* 网站本身不提供wiki功能，用户可以通过配置模版wiki后缀名，来转到wiki网址，默认wiki网址为Github地址（https://github.com/） ，用户可配置后缀名来转到Github的wiki地址。
* 可以在ctx.js文件中配置wiki默认网址
# 功能扩展
### 插件服务
* 全量插件：全量插件包括上传的所有插件，可以把编写好的插件（jar包）,通过页面上传服务器。全量插件只用来查看和获取，不做实际操作。
* 插件管理：不同的命名空间可以从全量插件里获取所需要的插件，获取的插件将在该命名空间下有效，并执行相应内容。
* 编写插件需要依赖jeecf-module-osgi模块，实现Plugin接口，其中process方法为被调用的方法，order方法返回值用于业务编排（优先级由小到大），默认为0。
### 虚表配置
* 通过配置虚表可以在线上进行数据库表管理（建表或删表），注意只在当前数据源有效时，才能执行次操作
* 通过配置虚表可以把虚表数据同步到数表配置中，供代码生成时选表使用，此操作无数据源有效限制