
```python
def five_jiecheng():
    i = 1
    j = 5
    while j > 0:
        print(i, '*', j, '=', i*j)
        i *= j
        j -= 1

# 输出：
# 1 * 5 = 5
# 5 * 4 = 20
# 20 * 3 = 60
# 60 * 2 = 120
# 120 * 1 = 120

# 方法二：
def five_jiecheng():
from functools import reduce
from operator import mul

print(reduce(mul, range(1, 6)))

# 输出：
# 120

print("{:.2f}".format(3.011))
# 输出：
# 3.01

def mingpian():
    vcards = []

    while True:
        name = input("请输入姓名：")
        age = input("请输入年龄：")
        danwei = input("请输入工作单位：")
        dianhua = input("请输入电话：")

        item = [name, age, danwei, dianhua]

        vcards.append(item)

        print(vcards)
        print("Do you want to quit?")
        content = input()
        print(content)

        if content == "Yes":
            break


```
```basic operations of MySQL
-- 链接数据库
mysql -uroot -pmysql
mysql -uroot -p

Attention:-- 语句最后需要有分号;结尾

--显示数据库版本
select version();

--显示时间
select now();

 -- 查看所有数据库
show databases;

-- 创建数据库
-- create database 数据库名 charset=utf8mb4;

-- 查看创建数据库
show create database 数据库名;

--查看当前使用的数据库
select database();

--使用数据库
use 数据库名；

--删除数据库
drop database 数据库名;

--
--
--数据库表的操作
--查看当前数据库中所有表
show tables;

--创建表
create table 表名(字段名 类型 约束， 字段名 类型 约束);

--查看表的创建语句
show create table 表名;

--查看表结构
desc 表名;

--
--修改表操作
--添加字段
alter table 表名 add 字段名 类型;

--修改字段（不重命名版）
alter table 表名 modify 字段名 类型及约束;

--修改字段（重命名版）
alter table 表名 change 原字段名 新字段名 类型及约束;

--删除字段
alter table 表名 drop 字段名;

--删除表
drop table 表名;

--
--增加
-------全列插入
insert into 表名 values(.., ..,..);

-------部分插入
insert into 表名 （字段名，..) values (内容, ..);

-------多行插入
insert into 表名 (字段名） values (内容， 内容， ..);

--修改
--------物理删除
delete from 表名 where 条件;

--------逻辑删除
---用一个字段来表示这条信息已经不能再使用了
alter table 表名 add is_delete bit default 0;
update set 表名 is_delete=1 where id=5;

--查询
--------查询所有字段
select * from 表名;

--------指定条件查询
select * from 表名 where 条件;

--------查询指定字段（列）
select 指定字段名1，2.. from 表名;

--------字段的顺序
select 指定字段名2，1... from 表名；

---------可以使用as为字段名（列）或表指定别名
select id as 序号, name as 姓名 from 表名 as s;
select students.name,students.gender from students;
select s.name, s.gender from students as s;

----消除重复行
select distinct gender from students;

--------------条件查询
--------------比较运算符
--查询大于18岁的信息
select * from students where age>18;
--小于--------------<
--大于等于---------->=
--小于等于---------->=
--等于--------------=
--不等于------------!=或者<>
------------------逻辑运算符
----and
select * from students where age>18 and gender="女";
----or
select * from students where age>18 or height>=180;
----not
select * from students where not (age>18 and gender="女");

----------模糊查询
------like   和   % 搭配使用
-----查询姓名中以“小”开头的名字
select name from students where name like "小%"

-----_ 下划线
----------查询2个字的名字
select name from students where name like "__";
-----------查询3个字的名字
select name from students where name like "___";

---------rlike 正则匹配
------查询以周开头的姓名
select name from students where name rlike "^周";
------查询以周开始以杰结尾的姓名
select name from students where name rlike "^周.*杰";

-----范围查询
---------in 表示在一个非连续的范围内
-------查询年龄为18和34的姓名
select name from students where age in (18,34);

---------not in 不在非连续的范围之内
---------年龄不在18，34岁的信息
select name,age from students where age not in (18,34);

--------between...and...表示在一个连续范围内
----------查询年龄在18——34之间的信息

select * from students where age between 18 and 34;
 
-------not between...and...表示不在一个连续的范围内
select * from students where age not between 18 and 34;

----------空判断
------查询某个字段信息为空的信息
select * from students where 字段名 is null;
-------判断非空
select * from students where 字段名 is not null;

-----------排序  
----asc 升序
----desc 降序
--查询年龄在18——34之间的女生，身高降序排
select * from students where (age between 18 and 34) and gender="女" order by height desc;
--查询年龄在18到34岁之间的女性，身高从高到矮排序, 如果身高相同的情况下按照年龄从小到大排序
select * from students where (age between 18 and 34) and gender="女" order by height desc, age;

--------聚合函数
--count 总数
select count(*) from students where gender="男";

---max 最大值
select max(age) from students;

---min 最小值
select min(height) from students;

---sum 求和
select sum(age) from students;

---avg 平均值
select avg(age) from students;
select sum(age)/count(*) from students;

---round 四舍五入 round(123.23, 1)保留一位小数
select round(avg(age), 2) from students;

----------------分组
------------group by
--查询所有性别
select distinct gender from students;
select gender from students group by gender;

-----------group_concat(...)
--查询同种性别中的姓名
select gender,group_concat(name) from students group by gender;
select gender,group_concat(name, age) from students group by gender;

--查询同种性别中的人数count(*)
select gender,count(*) from students group by gender;

------having
--查询每种性别的平均年龄
select gender,group_concat(name,age) from students group by gender  having avg(age)>30;









-----数据库的备份
mysqldump -uroot -p 数据库名 > xxx.sql





