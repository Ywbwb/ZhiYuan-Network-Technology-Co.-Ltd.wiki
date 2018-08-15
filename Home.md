Welcome to the zhiyuan wiki!
# 4.12
WMPageController/IQKeyboardManager/HMSegmentedControl/MXPagerView/WRNavigationBar/CYTabBar 搭界面常用框架


# 4.25
uitableviewCell执行move操作时，要求是修改源数据同时设定与indexpath.row相关联的title。对cell设置title时，获取cell的方法一定要异步执行，如果不在异步里面执行，在move方法未结束时获取到的cell是就移动之前的cell。异步执行的话，就是等待move主线程执行结束，就能获取到正确的cell。
# 7.21 
### 完全二叉树
如果深度为k，除了深度为k的那一层，1--(k-1)层结点数都为最大个数。并且第k层的所有结点都连续集中在左子树
### 满二叉树
深度为k，1-k结点数都达到最大
# 7.30
## Exception Code
### 0xbaaaaaad 
此种类型的log意味着该Crash log并非一个真正的Crash，它仅仅只是包含了整个系统某一时刻的运行状态。通常可以通过同时按Home键和音量键，可能由于用户不小心触发
### 0xbad22222 
当VOIP程序在后台太过频繁的激活时，系统可能会终止此类程序
### 0x8badf00d 
程序启动或者恢复时间过长被watch dog终止
### 0xc00010ff 
程序执行大量耗费CPU和GPU的运算，导致设备过热，触发系统过热保护被系统终止
### 0xdead10cc 
程序退到后台时还占用系统资源被终止
### 0xdeadfa11 
程序无响应用户强制关闭
# 8.15
### block
block就是一个带有局部变量的匿名函数（没有名称的函数）。用法已经很熟悉了，通常在目标类头文件当做属性调用。__block以及__weak的用法也不提及了，这里记载一下容易忘记的东西。
它可以捕获外部变量的临时值，在外部变量值变化之后也不会影响它的状态。例如
`int a = 0;  
void (^myBlock)(void) = ^{  
     printf("a is %d",d);  
};  
a = 2;  
`
这时候会打印出"a is 0",当a用__block修饰后打印出2
### 3DTouch
使用3DTouch调用系统的分享功能时，不需要手动调用UIActivityViewController然后弹出模态视图来实现，当app上线后系统自己会实现这一步