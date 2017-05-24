## Python常用模块之sys
sys模块提供了一系列有关Python运行环境的变量和函数。

## sys模块的常见函数列表
* sys.argv：实现从程序外部向程序传递参数。
* sys.exit([arg])：程序中间的退出，arg=0为正常退出。
* sys.path：获取指定模块搜索路径的字符串集合，可以将写好的模块放在得到的某个路径下，就可以在程序中import时正确找到。
* sys.platform：获取当前系统平台。
* sys.builtin_module_names：返回一个列表，包含内建模块的名字。
* sys.modules：sys.modules是一个全局字典，该字典是python启动后就加载在内存中。每当程序员导入新的模块，sys.modules将自动记录该模块。当第二次再导入该模块时，python会直接到字典中查找，从而加快了程序运行的速度。它拥有字典所拥有的一切方法。
* sys.stdin,sys.stdout,sys.stderr：stdin,stdout以及stderr变量包含与标准I/O流对应的流对象。如果需要更好地控制输出，而print不能满足你的要求，它们就是你所需要的。你可以替换它们，这时候你就可以重定向输出和输入到其它设备(device)，或者以非标准的方式处理它们。

### sys.argv
可以用sys.argv获取当前正在执行的命令行参数的的参数列表(list)。sys.argv[0]代表当前程序名，sys.argv[1]代表第一个参数，以此类推。

### sys.exit(n)
执行到主程序末尾，解释器自动退出，但是如果需要中途退出程序，可以调用sys.exit()函数，带有一个可选的整数参数返回给调用它的程序，表示你可以在主程序中捕获对sys.exit的调用。（0是正常退出，其他为异常。）  
```python
import sys

print 'running...'

try:
    sys.exit(1)
except SystemExit:
    print 'SystemExit exit 1'

print 'excited'
```
上述代码运行结果为：  
```
running...
SystemExit exit 1
exited
```

### sys.path
path是一个目录列表，供Python从中查找第三方扩展模块。在python启动时，sys.path根据内建规则、PYTHONPATH变量进行初始化。  
```
>>> sys.path
['', '/usr/local/lib/python2.7/dist-packages/setuptools-0.6c11-py2.7.egg', '/usr/local/lib/python2.7/dist-packages/Django-1.9.12-py2.7.egg', '/usr/lib/python2.7', '/usr/lib/python2.7/plat-x86_64-linux-gnu', '/usr/lib/python2.7/lib-tk', '/usr/lib/python2.7/lib-old', '/usr/lib/python2.7/lib-dynload', '/usr/local/lib/python2.7/dist-packages', '/usr/lib/python2.7/dist-packages']
```
有时候为了让python能够找到我们自己定义的模块，需要修改sys.path的内容。使用`sys.path.insert(0, 'test')`或`sys.path.append("自定义模块路径")`可以添加自定义的module。

## Reference
[Python常用模块之sys](http://www.cnblogs.com/vman/p/5555559.html)  
[python之sys模块详解](http://www.cnblogs.com/cherishry/p/5725184.html)