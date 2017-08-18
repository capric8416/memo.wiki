
```python
def five_jiecheng():
    i = 1
    j = 5
    while j > 0:
        print(i, '*', j, '=', i*j)
        i *= j
        j -= 1

# 输出：
# 1 * 5 = 5
# 5 * 4 = 20
# 20 * 3 = 60
# 60 * 2 = 120
# 120 * 1 = 120

# 方法二：
def five_jiecheng():
from functools import reduce
from operator import mul

print(reduce(mul, range(1, 6)))

# 输出：
# 120

print("{:.2f}".format(3.011))
# 输出：
# 3.01

def mingpian():
    vcards = []

    while True:
        name = input("请输入姓名：")
        age = input("请输入年龄：")
        danwei = input("请输入工作单位：")
        dianhua = input("请输入电话：")

        item = [name, age, danwei, dianhua]

        vcards.append(item)

        print(vcards)
        print("Do you want to quit?")
        content = input()
        print(content)

        if content == "Yes":
            break


```






