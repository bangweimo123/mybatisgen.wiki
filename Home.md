# 一.mybatisgen是什么
mybatisgen是对mybatis generator的二次封装,在原先的mybatis generator的基础上添加了一些新的方法和不同的配置方式,能够让我们方便的使用mybatis generator的功能,同时接入也相对更加简单。
# 二.怎么用
项目地址:clone 项目
## step1.下载源码

git clone ssh://git@git.dianpingoa.com/opplatform/mybatisgen.git

## step2.进入目录,执行脚本

sh init.sh -c
***

说明:
-i 会将修改了的代码通过mvn打包,导入到src/test/resources目录下,然后将该目录下的所有文件都复制到/data/mybatisgen/目录下
-r 会刷新/data/mybatisgen/目录下的内容
-c 复制src/test/resources目录下的内容到/data/mybatisgen/目录下

## step3.修改配置文件
使用vim 打开/data/mybatisgen/mybatisgen.properties,修改里面的配置项
配置项参考:

默认配置

user.target.code.project=src/main/java  ---默认配置,生成代码的位置

user.target.resources.project=src/main/resources --默认配置,生成的sqlmap位置

user.rename.example.alias=  --可以针对Example做重命名

user.rename.pk.alias=true   --默认配置,默认可以将PrimaryKey改为主键

user.driver.location=/data/mybatisgen/mysql-connector-java-5.1.6.jar --默认地址

jdbc.driver=com.mysql.jdbc.Driver – mysql driver

user.table.name0.alias=

user.table.name1.alias=

user.table.name2.alias=

user.table.name3.alias=

user.table.name4.alias=

user.table.name5.alias=

user.table.name6.alias=

user.table.name7.alias=

user.table.name8.alias=

user.table.name9.alias=


user.driver.location=  --mysql位置 默认是/data/mybatisgen/mysql-connector-java-5.1.6.jar

user.target.project.location=  --项目具体地址

user.sqlmap.config.location.package=  --sqlmap 配置文件的地址

user.javamodel.location.package=  --javamodel的包

user.sqlmap.location.package=  --具体sqlmap的位置

user.dao.location.package= －－javadao的包

jdbc.url= --mysql地址

jdbc.schema= --mysqlschema

jdbc.username=--mysql username

jdbc.password= --mysql password

user.rename.example.alias=Condition --别名

user.table.name1= --表名,一次最多十个

user.table.name2= --表名,一次最多十个

注:当然你可以给这个文件重命名,比如:mybatisgen-XXX.properties
## step4.执行脚本将生成的代码写入到具体项目
sh /data/mybatisgen/mybatisgen.sh  --默认读取 /data/mybatisgen/mybatisgen.properties
sh /data/mybatisgen/mybatisgen.sh mybatisgen-XXX.properties --执行需要执行的配置文件
## step5.确认生成的代码已经存在
## step6.注意事项
生成的文件应该是不要去修改的,如果需要手动添加方法,不要在源文件修改,而是自己定义项目的目录做开发