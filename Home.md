### 2017-06-22
基于mybatis-generator， 扩展对MySQL支持，实现以下功能：

***
> 1.支持基于ON DUPLICATE KEY UPDATE生成的插入或更新：insertOrUpdateBySelective;

> 2.支持分页查询：selectPaginationByExample;

> 3.支_持批量插入: batchInsert;

> 4.支持批量更新：batchUpdateByPrimaryKey, batchUpdateByPrimaryKeySelective;

<table> 新增以下配置：
`
    <table tableName="console_user" domainObjectName="ConsoleUser"
           enableSelectPaginationByExample="true"
           enableInsertOrUpdateBySelective="true"
           enableBatchInsert="true"
           enableBatchUpdateByPrimaryKey="true"
           enableBatchUpdateByPrimaryKeySelective="true">
      <property name="useActualColumnNames" value="true"/>
      <generatedKey column="Id" sqlStatement="MySql" identity="true"/>
    </table>
`
shell脚本：
`
#!/bin/bash
echo 'generate start-------------->>>>>'

java  -classpath src/mybatis-generator/mysql-connector-java-5.1.30.jar:src/mybatis-generator/mybatis-generator-core-1.3.6-SNAPSHOT.jar org.mybatis.generator.api.ShellRunner -configfile src/mybatis-generator/generatorConfig.xml -overwrite

echo " "
echo "========================finish=========================="
`

