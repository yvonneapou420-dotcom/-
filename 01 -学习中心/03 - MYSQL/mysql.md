# 一  数据库基本概念

数据（Data）：描述数据的符号

数据库（DataBase）：存储数据的仓库

数据库管理系统（DataBase Manage System）：用于管理数据库的计算机软件

数据库系统（DataBase System）：

- 狭义上讲由数据库、数据库管理系统和用户组成

- 广义地说还包括硬件、操作系统、应用程序和维护人员等

数据库管理员（DBA）：数据库管理维护人员

实体（Entity）：世间万物皆对象  所有的对象都可以看成是真实存在的个体

属性（Attribute）：描述实体的信息---名词

键属性（Key）：可以唯一标识一个实体的属性

表（table）：关系型数据库中以表格(二维)的形式存储数据

行（row）：表格中一行数据代表一个实体

列（column）：代表实体的字段 属性

关系（relation）：实体与实体的联系

## 二 常用的关系型数据库【背过】

DB2、Oracle、SQL Server、MySQL、Sqlite、PostgreDB、Sybase、达梦、人大金仓

## 三 MySQL卸载和安装【掌握】

卸载流程：停服务，卸载程序，删目录，删注册表,重启

打开服务：计算机  右键 管理 服务 或者  win+R 打开运行  ，写 services.msc

打开注册表：regedit

安装流程：选类型，选位置，配置端口号、密码、服务

配置环境变量：

此电脑  右键 属性，高级系统设置，环境变量，

在 path里添加mysql的安装路径中的bin的路径

默认端口号是3306，用户名是root

四  MySQL基础命令 【背过】

1. 终端连接数据库命令：  mysql [-h ip地址 -P 端口号] -u 用户名 -p密码  [数据库名]

2. 查看所有的数据库：  show databases;

3. 创建数据库：  create database 数据库名;

4. 使用数据库：  use 数据库名

5. 登录后导入sql文件：

SET NAMES utf8mb4;    # 设置字符集,否则 中文会报错

source  sql文件路径   # 注意末尾不要写分号， 例如source D:/sql/backup.sql;   windows 路径用 / 或者 \\

6. 查看所有的表：  show tables;

7. 查看表结构：  desc 表名;

8. 查看创表语句： show create table 表名;

9. 删除数据库： drop database  数据库名;

10. 退出 MySQL ：exit;
# 二：

## 一  SQL语言语句分类(背)

1、数据定义语言DDL，常用命令有 create  创建、drop  删除、alter  更改

2、数据操纵语言DML，常用命令有 insert 插入、update 修改、delete 删除

3、数据查询语言DQL，常用命令有 select  选择

4、数据控制语言DCL，常用命令有 grant 授权、revoke  撤销

5、事务控制语言TCL，常用命令有 start transaction   开始事务、commit  提交、rollback  回滚、savepoint 设置保存点（坐标点）

## 三：DDL

### 1、创建表的语法

CREATE TABLE [IF NOT EXISTS] 表名(

字段名 数据类型 列约束 字段说明,

字段名 数据类型 列约束 字段说明,

字段名 数据类型 列约束 字段说明,

.....

表约束,

表约束.....

) 表说明

### 2、删除表

DROP TABLE 表名

### 3、修改表的结构

ALTER TABLE 表名 更改关键字 更改列操作;

更改关键字：

- 添加列：add 字段名 数据类型 [约束 字段说明]

- 删除列：drop   字段名

- 修改列的数据类型 长度 约束：modify  字段名 数据类型  [约束 字段说明]

- 修改列名或者类型：change  旧列名 新列名 数据类型  [约束 字段说明]

三  MySQL常用的数据类型

1、字符数据类型：char 固定长度字符串、varchar 可变长度字符串、text  长文本

2、数值数据类型：int 整数、decimal 定点数，float 浮点数

3、日期时间数据类型：  datetime

4、布尔数据类型 : bit

四 注释

单行：# 注释内容  或者 -- 注释内容

多行：/* 多行注释 */

五  数据完整性

1、实体完整性   要求行是唯一的

- 主键约束：PRIMARY KEY

- 唯一约束：UNIQUE

- 自增特性：auto_increment

2、域完整性    对列(字段)进行约束

- 数据类型

- 默认约束： DEFAULT  默认值（常量值直接写，函数加 小括号 ，例如  default(now())）

- 非空约束：NOT NULL

- CHECK约束： CHECK(表达式)

3、参照完整性(引用完整性)  一个表中的某一列数据引用另外一张表的主键列或者唯一列数据

- 外键约束：foreign KEY(外键列名) references 主表(主键列)

4、用户自定义完整性

- 存储过程：procedure

- 触发器：trigger

面试题

char和varchar的区别

1)char和varchar都是MySQL数据库用于表示字符串的数据类型

2)其中char类型用于定长字符串、varchar用于可变长度字符串

3)char数据类型常用于列的值比较固定，且长度一致的字段。如:身份证、手机号。

4)varchar常用于值比较多，且长度不同的列。

一  操作符

1、算术：+  -  * (乘法)  /(除法)  %(取余)

2、比较：>(大于)  >=（大于等于） <（小于）  <=（小于等于）  =（等于）  <>(不等于，!=)

3、赋值：=

4、逻辑：and  && (和，与) or ||（或） not !（非，不）

and:只有多个条件都为真时 ，结果才为真

or:多个条件中只要有一个为真时 ，结果才为真

not:取反

5、集合操作符 ：union

### 二  插入语句

单行插入的语法：insert into 表名  [(列名,... 列名)] values(值,... 值);

多行插入的语法：insert into 表名  [(列名,... 列名)] values(值,... 值),... (值,... 值);

插入的注意事项：

0. SQL语句不区分大小写

1. 如果不写列名，代表给所有列（包括自增列）赋值

2. 如果写列名，列和值的数量、类型、顺序一致

3. 表名，列名直接写，不能加引号

4. 文本类型和日期类型需要用单引号括住，数值类型，null直接写

5. 不能违反任何约束

6. 所有的符号都是英文的

7. 如果要插入默认值，可以写 default（不能加引号）,也可以不写列名

8. 多个列和值之间 逗号间隔

### 三 修改语句

语法：
```
UPDATE 表名 
SET 字段名=值 [,字段名=值...] 
[WHERE 子句]
```


修改注意事项：

1. 不写where 子句代表修改全部行

2. 加上where子句 是为了实现对部分行修改

3. where 子句的作用是对表中的数据进行筛选

- 通常子句的结构是  字段名 操作符 值

- 条件筛选  使用比较操作符  = <> > < ...

- 组成员筛选  使用  IN    可以使用or逻辑符号连接多条件替换

- 范围筛选   BETWEEN 较小值 AND 较大值

- 模糊匹配 LIKE

- 空值判断  IS NULL

4. 多个条件使用逻辑运算符间隔

### 四  delete 删除语句

语法：
```
DELETE FROM 表名 
[WHERE 子句]
```

delete注意事项：

1. 不加where字句代表删除表中全部数据，加上where会删除满足条件的行

2. 删除数据不会影响表的结构信息

### 五  TRUNCATE截断表

语法：TRUNCATE TABLE 表名

注意事项：

1.truncate只能删除所有数据

2.删除后自增列重新编号

3.不能删除有外键关系的主表数据。

## 四： 导入和导出

导出： mysqldump [-h 主机名或者IP -P 端口号] -u用户名 -p密码 数据库名 [表名] > 文件名.sql

导入：mysql [-h 主机名或者IP -P 端口号] -u用户名 -p密码 数据库名 < 文件名.sql

### 二 基础查询

1、获取指定列结果：SELECT 列名,列名.... FROM 表名;   # * 代表所有列

2、列别名：SELECT 列名 [AS] 别名  .... FROM 表名;

3、WHERE条件

1）简单比较测试：SELECT 列名,列名.... FROM 表名 WHERE 列名 比较运算符 表达式;

2）范围测试：SELECT 列名,列名.... FROM 表名 WHERE 列名 BETWEEN 较小值 AND 较大值 ;

3）组成员测试：SELECT 列名1[,列名2…列名n] FROM 表名 WHERE 列名 [NOT] IN (表达式1,表达式2[,…表达式n])

4）模式匹配测试：SELECT 列名1[,列名2…列名n] FROM 表名 WHERE 列名 [NOT] LIKE 条件

通配符：% 任意长度的字符  ， _ 一个字符

5）空值测试：SELECT 列名1[,列名2…列名n] FROM 表名 WHERE 列名 IS [NOT] NULL

5、聚合函数：

max(列名):最大

min(列名):最小

avg(列名):平均

sum(列名):求和

count(列名或者*或者常量值):计数

6、分组查询：SELECT 分组列名,聚合函数 FROM 表名 GROUP BY 分组列名 [,分组列名....]

7、HAVING分组后筛选：SELECT 分组列名,聚合函数 FROM emp GROUP BY 分组列名 [,分组列名....] HAVING 聚合函数 操作符 值

8、查询结果排序：SELECT 列名1[,列名2…列名n] FROM 表名 ORDER BY 表达式 [ASC|DESC]   # asc升序（默认是升序），Desc 降序

9、LIMIT分页查询：SELECT 列名1[,列名2…列名n] FROM 表名 limit [(页码-1)*页容量,]页容量

10、DISTINCT去重：SELECT DISTINCT 列名1[,列名2…列名n] FROM 表名

### select总结：
```

select   [DISTINCT]  查询结果

from 表名

[where 条件]

[group by 列名]

[having 条件]

[order by 列名  [asc | desc ]]

[limit [(页码-1)*页容量,]页容量]
```
```
```

注意：limit 后边只能跟整数常量，不能跟运算式

面试题：

1、WHERE和HAVING的区别

语法结构不同：WHERE 子句紧跟在FROM子句之后，HAVING 子句通常与GROUP BY子句一起使用

应用时机不同：WHERE 子句在对数据进行分组操作之前起作用，HAVING 子句在数据已经完成分组之后执行筛选操作

作用对象不同：WHERE 子句作用于数据表中的每一行数据，HAVING 子句作用于分组后的结果集

使用限制不同：WHERE 不能使用聚合函数，HAVING 子句通常与聚合函数一起使用

where子句紧跟在FROM子句之后,在对数据进行分组操作之前起作用,作用于数据表中的每一行数据,不能使用聚合函数

HAVING 子句通常与GROUP BY子句一起使用,在数据已经完成分组之后执行筛选操作,作用于分组后的结果集,通常与聚合函数一起使用

2、count(1)count(**)count(列名)区别

执行效果：count(1)count(**) 不忽略NULL，count(列名) 忽略NULL

执行效率：count(*)≈count(1)>count(列名)

## 五： 子查询

1、定义：

子查询是指在一个查询语句中，还包含了多个其他的查询。其中，包含了其他查询的查询叫“父查询”，被包含的查询叫做“子查询”。

2、分类

### 1）非相关子查询：使用比较运算符或者in的子查询

语法：
```
SELECT 列名 
FROM 表名

WHERE 列名 比较运算符或者[not] in  (子查询)
```

### 2）相关子查询：使用EXISTS或NOT EXISTS的子查询

语法：
```


SELECT 外层字段

FROM 外层表 外层别名

WHERE 外层字段 运算符   或者  [NOT] EXISTS (

SELECT 内层字段
FROM 内层表 内层别名
WHERE 内层别名.关联列 = 外层别名.关联列  
-- 核心：引用外层表，形成关联

);

```



### 二 连接查询

1、定义

一个查询同时涉及两个以上的表

2、分类 【面试题】

1）内联接

定义：内联接（自然连接）将两个表中的列进行比较，将两个表中满足联接条件的行组合起来，作为结果

语法：

-- 语法结构一
```
SELECT 列名 
FROM 表1 
[INNER] JOIN 表2 
ON 表1.列 = 表2.列
```

-- 语法结构二

SELECT 列名 FROM 表1,表2 WHERE 表1.列 = 表2.列

2）外联接

定义：外连接查询用于返回两个表中满足连接条件的记录，同时保留不满足条件的记录，并用 NULL 填充缺失的一方。

语法：
```


SELECT 列名

FROM 左表 
<LEFT|RIGHT> [OUTER] JOIN 右表 
ON 左表.列 = 右表.列

```

左外连接左表是主表，右外连接 右表是主表

3）自联接

定义：自联接是将同一个表的不同行联接起来

语法：

SELECT 列名

FROM 表1 别名1 [INNER] JOIN 表1 别名2

ON 别名1.列 = 别名2.列

4）交叉联接 【了解】

SELECT 列名 FROM 表1 ,表2

注意：重名的列一定要写 表名.列名

补充：

多表修改语法：

UPDATE 表1

[INNER|LEFT|RIGHT] JOIN 表2 ON 表1.字段 = 表2.字段

[JOIN 表3 ON ...]

SET 表1.列1 = 值1,表2.列2 = 值2

[WHERE 过滤条件];

多表删除语法：

DELETE 表1别名[,表2别名]   # 可以同时删除多个表的数据

FROM 表1 别名

[INNER|LEFT|RIGHT] JOIN 表2 别名 ON 关联条件

[WHERE 筛选条件];

总结：

select [distinct] 查询结果

from 表名[,表名2...]

[inner|left|right join 表 on  表名.列名=表.列名]  #连接查询

[where 条件]   # 条件

[group by 列名]  # 分组

[having 条件]   # 分组后筛选

[order by 表达式  [asc | desc ]]  #排序

[limit [(页码-1)*页容量,]页容量]  #分页

面试题

1、相关子查询和非相关子查询的区别？

1）执行时机：非相关子查询先执行子查询语句，相关子查询先执行父查询语句

2）执行次数：非相关子查询只执行一次 ,相关子查询被执行多次，父查询中有多少条记录，子查询就会被执行多少次。

3）能否独立执行：非相关子查询不依赖外层查询，可以独立执行，相关子查询依赖外层查询，不能独立执行

非相关子查询先执行子查询语句，子查询只执行一次，不依赖外层查询，可以独立执行

相关子查询先执行父查询语句，子查询会被执行多少次，依赖外层查询，不能独立执行

2、IN和EXISTS的对比

1）用法：in可以与常量列表或者子查询一起用，exists只能与子查询一起用

2）功能：in用于查询值是否在列表中，exists用于检查子查询是否返回结果

3）子查询结果：in的子查询结果只能是一个列，exists的子查询结果可以是多个列

4）性能：子查询结果少时in更快，否则  exists更快

5）空值处理：in无法用等值比较来匹配空值，exists可以判断结果中是否有空值

in可以与常量列表或者子查询一起用，用于查询值是否在列表中，子查询结果只能是一个列，子查询结果少时in更快，无法用等值比较来匹配空值

exists只能与子查询一起用，用于检查子查询是否返回结果，子查询结果可以是多个列，子查询结果多用exists快，可以判断结果中是否有空值

3、查询语法的执行顺序

先找表from，再连表join，过滤行where、分组聚合group by、筛选having、选列select、排序order by、截断 limit

4、MySQL中左联接和右连接的区别，什么时候会用到？

左连接是以左边表为基准，左表所有记录都保留，右表匹配不到就 null。

右连接正好反过来，拿右边表当基准。

实际开发大多用左连接，比如查询全部客户以及他们订单，没下单客户也要显示。

右连接很少写，调换表顺序用左连接就能实现一样效果。

5、内连接和外连接的区别，使用场景

内连接只显示两张表匹配成功的数据，不显示没有匹配上的数据。

外连接会强制保留某一张表的全部行，匹配不到的字段填 NULL，分左、右连接。

如果需求要求两边记录都存在就用内连接；

如果需要保留某张表全部数据，哪怕关联不到数据，就用外连接，开发里左连接用的最多。

6、SQL多表联查的时候，如何优化查询效率？

关联字段一定要建立索引；

不要select *，只查询需要的字段；

小表驱动大表，用数据量小的表去关联大表

一 函数

1、字符函数：

1）从左边截取指定个数的字符：left(字符,长度)

2）从右边截取指定个数的字符：right(字符,长度)

3）从指定位置截取指定个数的字符（子字符串）：substring(字符,开始位置[,长度])    注意位置从1开始数

4）拼接：concat(字符,.....)

5）字符长度：char_length(字符)

6）字节长度：length(字符)

7）查找字符串1在字符串2中第一次出现的位置：locate(字符串1,字符串2[,开始查找位置]);   注意  如果没有得到0

8）替换，把源字符串中的字符串1替换为字符串2：replace(源字符串,字符串1,字符串2)

2、日期函数：

1）当前的日期和时间：now()

2）返回日期时间值的指定部分

日期部分（年月日）：DATE(日期)

时间部分（时分秒）：TIME(日期)

年：YEAR(日期)

月：MONTH(日期)

日：DAY(日期)

小时：HOUR(日期)

分钟： MINUTE(日期)

秒：SECOND(日期)

3）添加日期：ADDDATE

在一个日期（日期时间）值的基础上添加指定的部分（年、月、日，默认为日）

ADDDATE(日期,天数)

ADDDATE(日期,INTERVAL 数 日期的一部分)

4）天数差：DATEDIFF(日期1,日期2) 返回日期1减去日期2的天数。

5）日期差：TIMESTAMPDIFF(日期的一部分, 日期1，日期2)  得到日期差，     注意  日期2-日期1

6）格式化日期：date_format(日期,格式)，

格式  %Y 四位年，%m 月，%d 日，%H 24小时,%h 12小时，%p am或者pm,%i 分钟,%s秒，%W 周几

格式区分大小写

3、数学函数：

1）[0,1)  随机数：rand()

2）向上取整：ceiling(数字)

3）向下取整：floor(数字)

4）四舍五入：round(数字[,小数位数])

4、判空：IFNULL(expr1,expr2) 如果参数1为 NULL 将返回 参数2

二  窗口函数

1、定义：

窗口函数（Window Function）是对查询结果集的每一行，在其窗口（与当前行相关的行集合）上进行计算并返回一个值的函数。

2、语法

函数名(参数) OVER (

[PARTITION BY 分组字段]   -- 可选：按什么分组

[ORDER BY 排序字段]        -- 可选：组内按什么排序

[ROWS/RANGE 窗口范围]     -- 可选：限定计算范围,默认从第一行到当前行

) AS 别名

3、函数分类

3.1  排名函数

1）ROW_NUMBER() 连续排名

2）RANK()  跳跃排名

3）DENSE_RANK() 密集排名 ***

3.2 聚合窗口函数 ***

1）SUM(字段) 累计求和

2）AVG(字段) 移动平均

3）COUNT(字段)  累计计数

4）MAX(字段)/ MIN(字段)  最大/最小值

3.3 取值函数

1）FIRST_VALUE(字段)  窗口内第一行的值

2）LAST_VALUE(字段) 窗口内最后一行的值

3）LAG(字段, n, 默认值) 向上取第 n 行的值   ***

4）LEAD(字段, n, 默认值)  向下取第 n 行的值

5）NTH_VALUE(字段, n) 窗口内第 n 行的值

注意：排名、LAG、LEAD 这三类，OVER 里必须带 ORDER BY。

4、窗口范围，必须和order by 一起用

ROWS UNBOUNDED PRECEDING   -- 从第一行到当前行（默认值）

ROWS n PRECEDING       -- 前 n 行到当前行

ROWS n FOLLOWING     -- 当前行后n行

ROWS UNBOUNDED FOLLOWING  -- 窗口最后一行

ROWS CURRENT ROW    -- 当前行

ROWS BETWEEN n PRECEDING AND m FOLLOWING  -- 前 n 行到后 m 行

三    列转换和行专列

1、列转行

1） case…when…then:     sum(case 列名 when 值 then 列名2 else 0 end )

2）if:  sum(if(列名=值,列名2,0 ))

3）GROUP BY ... WITH ROLLUP    ,在分组结果末尾增加一行汇总

2、列转行

使用union [all] 拼接查询结果

面试题：

UNION和UNION ALL区别？

1. 显示结果：Union 结果不包括重复行，Union All 包括重复行。

2. 对排序的处理：Union 操作会按照字段的顺序进行排序，而 Union All 操作则不会对结果进行排序。

3. 效率：Union的执行效率相对较低，Union All的执行效率相对较高。

一  触发器

1、定义：

触发器（Trigger）是一种特殊的存储程序，它会在指定的表上发生特定事件（INSERT、UPDATE 或 DELETE）时自动执行。

2、创建语法：

CREATE TRIGGER 触发器名称

触发时机 触发事件

ON 表名

FOR EACH ROW

触发器操作

触发时机：BEFORE、AFTER

触发事件：INSERT、UPDATE、DELETE

可以使用两个内存表new和old得到列的值

3、查看：SHOW TRIGGERS;

4、删除：DROP TRIGGER 触发器名;

二  视图

1、定义：

视图是一种数据库对象，以经过定制的方式显示来自一个或多个表的数据，本质就是一条查询语句

2、创建语法：

CREATE [OR REPLACE] VIEW 视图名

[(列别名 [，列别名] … )]

AS 查询语句

[WITH [local|cascaded] CHECK OPTION];

3、查看当前数据库的所有视图

SHOW FULL TABLES WHERE Table_type = 'VIEW';

4、删除视图

DROP VIEW 视图名;

三 索引

1、定义：

**索引（Index）是一种帮助 MySQL 更快查找数据的数据结构。**

但索引并不是越多越好，因为它也有代价：

1. 会占用额外的存储空间。
    
2. 插入、删除、修改数据时，索引也可能需要更新。
    
3. 索引太多会增加维护成本。

2、分类

普通索引，主键索引，唯一索引，全文索引

3、创建语法

CREATE [UNIQUE|FULLTEXT] INDEX 索引名

ON 表名 (索引列名,...)

4、查看

查看某张表的索引：SHOW INDEX FROM 表名;

查看索引使用情况：EXPLAIN SELECT ...;

5、删除

DROP INDEX 索引名 ON 表名;

四 用户管理

1、查询所有用户：SELECT Host,User FROM mysql.user;

2、查询当前用户：SELECT USER();

3、创建用户：

CREATE USER 全局用户名 [IDENTIFIED BY 'password'];

注意：

- 密码必须引起来

- 全局用户名的形式为：用户名@host，如果只写用户名，则host默认为'%'

- 用户名区分大小写

4、删除用户：

DROP USER 全局用户名;

5、授权

GRANT 权限

ON {表名 | * | *.* | 数据库名.*}

TO 全局用户名

[WITH GRANT OPTION];  #允许被授权的用户将自己拥有的权限再授予给其他用户

6、删除权限

REVOKE 权限   ON {表名 | * | *.* | 数据库名.*}    FROM 全局用户名

面试题：

1、索引什么情况下会失效

- 单独引用复合索引里非第⼀位置的索引列

- 对索引列进行运算导致索引失效。

- 对索引应用内部函数，这种情况下应该建立基于函数的索引

- 类型错误，如字段类型为varchar，where条件用number。

2、MySQL 底层引擎是什么？索引结构是什么？

-  MySQL 索引底层原理

- MySQL 默认存储引擎是 InnoDB（MySQL 8.0 默认配置下），InnoDB 最主要的索引结构是 B+Tree（多叉平衡搜索树）。
    
- B+Tree 可以通过横向变宽、纵向变矮的方式降低树的高度，减少查找过程中需要访问的节点数量，从而减少磁盘 I/O，提高查询效率。
    
- B+Tree 的索引值是有序的，不仅支持等值查询，还支持范围查询、排序等操作。
    
- B+Tree 的叶子节点通过指针连接，方便进行范围遍历。
	
- 主键索引是聚簇索引：数据行本身就存放在主键索引的叶子节点，叶子节点保存完整行数据。
	
- 普通索引（二级索引）叶子节点存的是主键值，查到主键之后，再回表去主键索引拿完整数据。

一 存储过程

1、定义

存储过程（Stored Procedure）是一种在数据库中存储复杂程序，以便外部程序调用的一种数据库对象。

存储过程是为了完成特定功能的SQL语句集。

2、创建语法

CREATE PROCEDURE 存储过程名 ([  [ IN | OUT | INOUT ] 参数名  类型 [,...]])

BEGIN

存储过程内容体

END

```MySQL
DELIMITER //

CREATE PROCEDURE get_user_amount()
BEGIN

    SELECT
        u.user_id,
        u.user_name,
        SUM(o.amount) AS total_amount
    FROM users u
    LEFT JOIN orders o
    ON u.user_id = o.user_id
    GROUP BY u.user_id, u.user_name;

END //

DELIMITER ;

```

3、调用存储过程

CALL 存储过程名(参数值);

4、查看当前数据库有哪些存储过程

SHOW PROCEDURE STATUS;

5、删除存储过程

DROP PROCEDURE 存储过程名;

二 变量

1、局部变量（存储过程内的局部变量，在其他语句之前）

1）声明：DECLARE 变量名[,...] 变量数据类型 [DEFAULT 值]

2）赋值：

方式一：SET 变量名= 表达式 [, 变量名= 表达式] ...

方式二：SELECT 列名 [,...] INTO 变量名 [,...] 表的表达式

2、会话变量（存储过程外的变量，不能声明，直接用）

方式一：SET @j变量名 = 值

方式二：SELECT 列名 [,...] INTO @变量名 [,...] 表的表达式

三 分支结构

1、if语法

IF 条件 THEN

条件为真时语句列表

[ELSEIF 条件 THEN

条件为真时语句列表] ...

[ELSE

条件不满足时语句列表]

END IF

2、CASE语法

CASE 变量名

WHEN 变量值 THEN 语句列表

[WHEN 变量值 THEN 语句列表] ...

[ELSE 语句列表]

END CASE

或者:

CASE

WHEN 检索条件 THEN 语句列表

[WHEN 检索条件 THEN 语句列表] ...

[ELSE 语句列表]

END CASE

四 循环

1、LOOP语句语法结构

[begin_label:] LOOP

语句列表

END LOOP [end_label]

2、REPEAT语句语法结构

[begin_label:] REPEAT

语句列表

UNTIL 条件

END REPEAT [end_label]

3、WHILE语句语法结构

[begin_label:] WHILE 条件 DO

语句列表

END WHILE [end_label]

4、循环结束关键字

LEAVE label  ,停止循环

ITERATE label，停止本次循环，进入下次循环

五 函数

CREATE FUNCTION 函数名(参数名1 类型, 参数名2 类型...)

RETURNS 返回值类型

-- 开启binlog必须写

[[NOT]  DETERMINISTIC | NO SQL | READS SQL DATA | MODIFIES SQL DATA] #函数特征子句

[COMMENT '函数注释']

BEGIN

-- 函数逻辑，最后必须 RETURN 返回值;

END ;

```MySQL
DELIMITER // # 定义结束符

CREATE FUNCTION my_add(
    a INT, #参数名 参数的数据类型
    b INT
)
RETURNS INT # 返回什么数据类型
DETERMINISTIC #保证相同的数据返回相同的结果
BEGIN
    RETURN a + b;
END //

DELIMITER ;
```

六 事务

1、定义

**事务（Transaction）的主要作用是保证一组数据库操作要么全部成功，要么全部失败，从而保证数据的一致性和可靠性。**

2、事务的特性

1）原子性。atomicity，或称不可分割性：一个事务（transaction）中的所有操作，要么全部完成，要么全部不完成，不会结束在中间某个环节。一个事务所有的操作不可再分割。

2）一致性。consistency：在事务开始之前和事务结束以后，数据库的完整性没有被破坏。

3）隔离性。isolation，又称独立性：数据库允许多个并发事务同时对其数据进行读写和修改的能力，隔离性可以防止多个事务并发执行时由于交叉执行而导致数据的不一致。

事务隔离分为不同级别，包括读未提交（Read uncommitted）、读提交（read committed）、可重复读（repeatable read）和串行化（Serializable）。

4）持久性。durability：事务处理结束后，对数据的修改就是永久的，即便系统故障也不会丢失

3、事务处理

1）开始事务：START TRANSACTION

2）提交事务：COMMIT

3）设置保存点：SAVEPOINT 保存点名;

4）回滚事务：

ROLLBACK;

ROLLBACK TO SAVEPOINT 保存点名;

4、处理异常

DECLARE exit HANDLER FOR SQLEXCEPTION, SQLWARNING, NOT FOUND ROLLBACK;



`coalesce()` 的作用是：

如果第一个参数是 NULL，就返回第二个参数。

