## 更改字体大小
* 打开eclipse，找到Window；
* 点击后在下拉菜单中找到Preferences；
* 在左边的菜单栏中找到General，Appearance在General展开后的第一行，点击展开Appearance；
* 找到Colors and Fonts，点击，这样我们就快找到我们要的了；
* 看到右边字体一列有很多的选项，我们只需要修改Basic里面的；
* 点击展开Basic，最下面有Text Font这个选项，点击；
* 然后右边的Edit被激活了，点击Edit；
* 在这里我们把字体修改成我们想要的；
* 点击Apply，然后点击OK就回到主界面。

## Ubuntu中为Eclipse添加桌面启动快捷方式
1. 终端代码：`sudo vi /usr/share/applications/eclipse.desktop`
2. 在弹出的文件中输入：  

    ```python
    [Desktop Entry]
    Encoding=UTF-8
    Name=Eclipse
    Comment=Eclipse IDE
    Exec=/opt/eclipse-mars-cpp/eclipse
    Icon=/opt/eclipse-mars-cpp/icon.xpm
    Terminal=false
    StartupNotify=true
    Type=Application
    Categories=Application;Development;
    ```
> Exec、Icon要修改为Eclipse的安装目录中其对应的位置。

3. 然后给该文件赋权，运行`sudo chmod u+x eclipse.desktop`命令即可。

## 快捷键大全
**1. Ctrl + Shift + R ：打开资源**  
    这组快捷键可以让你打开你的工作区间中任何一个文件，而你只需要按下文件名或mask名中的前几个字母。

**2. Ctrl + O：快速outline**  
    如果想要查看当前类的方法或某个特定方法，但又不想把代码拉上拉下，也不想用查找功能的话，就用ctrl + o吧！它可以列出当前类中的所有方法及属性，你只需输入你想要查询的方法名，点击enter就能直接跳转至你想去的位置。

**3. Ctrl + E：快速转换编辑器**  
    这组快捷键就帮助你在打开的编辑器之间浏览。使用ctrl + page down或ctrl + page up可以浏览前后的选项卡，但是在很多文件打开的状态下，ctrl + e 会更加有效率。

**4. Alt + 方向键：快速上下移动当前行**  
    这个组合将当前行的内容往上或下移动。在try/catch部分，这个快捷方式尤其好使。

**5. Ctrl + D：删除当前行**

**6. Ctrl + /：快速添加/取消注释**

**7. Ctrl + M：窗口最大化和还原**

**8. Ctrl + K & Ctrl + Shift + K：快速向下和向上查找选定的内容**

**9. Ctrl + L：定位到当前编辑器的某一行**

**10. Ctrl + Q：回到最后一次编辑的地方**  
    这个快捷键组合也是当你在代码中跳转后用的，特别是当你钻得过深，忘记你最初在做什么的时候。

**11. Ctrl + H：显示搜索对话框**  
    这个快捷键组合可以用于全局搜索，不限于当前页面的搜索，这是跟Ctrl + F不同的地方。

**12. Ctrl + Shift + T：打开类型**

**13. Ctrl + F11：运行当前页面的程序**