1：
$ WORD=car
$ echo $WORDs   //错误未定义
$ echo ${WORD}s  cars
2:
${!PARAMETER} //引用的参数不是PARAMETER自身，而是PARAMETER的值
$ PARAMETER=TEMP
$ TEMP="It's indirect"
$ echo ${!PARAMETER}
It's indirect
$ echo $PARAMETER
TEMP
3:${!PREFIX*} ${!PREFIX@} //列出以PREFIX开头所有的变量名


4：字符串的搜索与替换
$ MYSTRING="This is used for replacing string or removing string"
${PARAMETER/PATTERN/STRING}  $echo ${MYSTRING/string/characters }  This is used for replacing characters or removing string
${PARAMETER//PATTERN/STRING} $echo ${MYSTRING//string/characters }  This is used for replacing characters or removing characters 
${PARAMETER/PATTERN}         $echo ${MYSTRING/string }    This is used for replacing or removing string
${PARAMETER/PATTERN}         $echo ${MYSTRING//string/ }  This is used for replacing or removing 

5:求字符串的长度
${#PARAMETER}

