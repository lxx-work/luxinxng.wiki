#倒叙逐行打印每一个字符串里的字母
str = 'dhkso'
index = len(str)-1
while index >= 0:
    print(str[index])
    index = index-1