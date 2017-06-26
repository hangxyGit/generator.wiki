### 2017-06-22
基于mybatis-generator， 扩展对MySQL支持，实现以下功能：

***
> 1.支持基于ON DUPLICATE KEY UPDATE生成的插入或更新：insertOrUpdateBySelective;

> 2.支持分页查询：selectPaginationByExample;

> 3.支_持批量插入: batchInsert;

> 4.支持批量更新：batchUpdateByPrimaryKey, batchUpdateByPrimaryKeySelective;