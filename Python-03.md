##流重定向（stream redirection)
 python script1.py > saveit.tx

   在这个例子中,前面的运行中的 3 个输出行都存储到了 saveit.txt ,而不是显示出来。这通常叫做流重定向( stream redirection ),它用于文本的输入和输出,而且在 Windows 和类似 UNIX 的系统上都可以使用。它几乎和 Python 不相关( Python 只是支持它而已),因此,我们在这里略过有
关 shell 重定向语法的细节。