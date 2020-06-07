字符串与 字符串类型的变量之间用 **加号**
word == 'banana'
print('Your word,' + word + ', comes after banana.'）

但如果有其他类型如int ，就用 **逗号** 隔开
word = 'jjjj'
a = 8
print('ss '+word+':',a)
print('ss %s:%d' %(word,a)

The following example uses %d to format an integer, %g to format a floating-point number (don’t ask why), and %s to format a string

Print('In %d years I have spotted %g %s.' % (3, 0.1, 'camels')
输出'In 3 years I have spotted 0.1 camels.'