Welcome to the jobplus8-10 wiki!
# 出现乱码的话
1.新做数据库和网页统一使用utf-8编码  修改 /etc/mysql/my.cnf，将 mysql 编码设置为 utf8：client, mysqld, mysql
2.网页编码“<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />”
3.已存在数据库修改SHOW VARIABLES LIKE '%char%';

最关键的是要看“character_set_server”是否为 utf-8 编码，通常是因为 character_set_server 的编码为 latin1 而产生乱码的原因。
解决方法，执行语句修改：
set character_set_server='utf8';
4.python连接数据库使用的编码


conn=MySQLdb.connect(host='localhost',user='root',passwd='123456',db='test',port=3306,charset='utf8')
cur=conn.cursor()
cur.execute('SET NAMES UTF8')
5.python的默认编码

import sys        #提供了许多函数和变量来处理 Python 运行时环境的不同部分.
reload(sys)  
sys.setdefaultencoding('utf8')
6.原来数据库读取的汉字是GBK码，要先用GBK解码，再用UTF-8解码

sitename=sitename.decode('gbk').encode('utf-8')
7.出现了
用file *查到使用了:set fileencoding=utf8解决
8.实验楼复制粘贴使用ASCII编码，因此不能粘贴中文。
