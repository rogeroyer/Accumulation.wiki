### 方案一

```php
$sql = "select count(*) from table";  
$result = mysql_query($sql,$link);  
echo mysql_num_rows($result); 
```

> PHP使用该段代码查询表行数，发现不论表中有几行，查询结果皆为1，原因是count（*）的输出结果为长度是1的数组，所以不管表中有多少行，结果都是1。

### 方案二

```php
$sql = "select count(*) from table";  
$result = mysql_query($sql,$link);  
$row=mysql_fetch_array($result)[0]; 
```

### 方案三

```php
$sql = "select * from table";  
$result = mysql_query($sql,$link);  
$row= mysql_num_rows($result);   
```

> 方案二、三能得到正确答案。

- [参考网页](http://blog.csdn.net/qq_32193233/article/details/70673976)