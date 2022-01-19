实列1：修改文件的第一行
sed '1c<change line>' info.txt
实列2:修改匹配指定模式的行
sed '/cool/c<change line>' info.txt
实列3:修改文件的最后一行
sed '$<change line>' info.txt
实列3：删除文件中指定的行
sed '4d' info.txt
实列4：从指定的行开始删除，并每隔固定的行数删除一行
sed '4~2d' info.txt
实列5：删除指定范围内的行
sed '3,6d' info.txt
实列5：删除指定范围外的行
sed '3,6!d' info.txt
实列6：删除匹配模式的行
sed '/Productivity/d' info.txt
实列7：删除匹配模式指定行到文件尾
sed '/Productivity/,$d' info.txt
实列8：删除文件的空行
sed '/^$/d' info.txt
实列9：删除文件中不匹配指定模式的行
sed '/Databases\|Security/!d' info.txt
实列10：删除文件的指定范围内的行中匹配指定模式的行
sed '1,4{/etc\./d}' info.txt

sed 向文件插入

1：sed '5a\
> my good ' info.txt
向文件info.txt第五行增加my good

2：sed '/cool/c\
> my good ' info.txt
匹配文件cool的行后，增加 my good

3:sed '$a\
> ...
> ...
> ... ' info.txt
在文件尾增加多行内容
4：sed '3i\
>good'
在第3行之前增加good
