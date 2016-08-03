## map
map的具体用法没弄清楚，有待继续学习！  
1. aaa  
2. bbb  
3. ccc  
* aaa  
* bbb  
* ccc  
- aaa  
- bbb  
- ccc  
>  这里是引用  
要注意符号与文本间的空格

#### 插入链接  
[Baidu](http://baidu.com)  
#### 插入图片  
![Mou icon](http://mouapp.com/Mou_128.png)  

**这里是粗体**  
*这里是斜体*  
`from functools import reduce

def str2int(s):
    def fn(x, y):
        return x * 10 + y
    def char2num(s):
        return {'0': 0, '1': 1, '2': 2, '3': 3, '4': 4, '5': 5, '6': 6, '7': 7, '8': 8, '9': 9}[s]
    return reduce(fn, map(char2num, s))`
