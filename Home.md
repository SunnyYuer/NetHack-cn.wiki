# 汉化过程中需注意的
## 函数
### an()
位置：objnam.c

调用过程：an() -> just_an()

just_an()处理后，一般会给字符串前面加上"a "或者"an "

所以**在处理中文字符串时，要去掉an()，an(str)改为str**

# 游戏理解
### 职业神器
在NetHack/dat文件夹下的一些des文件中，每个职业都有各自的des文件

从des文件的的判断过程代码为sp_lev.c/spo_object() -> sp_lev.c/create_object() -> do_name.c/oname() -> artifact.c/exist_artifact()