fhand = open('mbox-short.txt')

cou = 0

for line in fhand:
    if not line.startswith('From') or line.startswith('From:'):continue#not这里只对前面条件有效
    data =line.split()[1]
    cou = cou + 1
    print(data)
print(cou)