可以凝视很长时间，困惑不解，也可以向某人寻求帮助，但是更快捷，更明智的方法是添加一条print语句。添加print语句的最佳位置就在程序失败所在的行之前，并打印出可能导致失败的数据。

现在，这种方法可能会产生很多行输出，但是至少您会立即对当前的问题有所了解。因此，我们words在第五行之前添加了变量的打印内容。我们甚至在行中添加前缀“ Debug：”，以便使常规输出与调试输出分开。
for line in fhand:
    words = line.split()
    print('Debug:', words)
    if words[0] != 'From' : continue
    print(words[2])

运行
Debug: ['X-DSPAM-Confidence:', '0.8475']
Debug: ['X-DSPAM-Probability:', '0.0000']
Debug: []
Traceback (most recent call last):
  File "search9.py", line 6, in <module>
    if words[0] != 'From' : continue
IndexError: list index out of range
