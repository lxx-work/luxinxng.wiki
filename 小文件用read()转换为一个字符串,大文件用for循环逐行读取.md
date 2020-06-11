fhand = open('words.txt')
data = fhand.read().split()
#print(type(data))
dic = {}
for word in data:
    dic[word] = 0
print(dic)