# BFPCode Demo

提供一些建议的使用方法，适用于版本 `1.6.1`

请先安装 `BFPCode 1.6.1`版本 ：
``` shell
>python3 -m pip install BFPCode=1.6.1
```
## BrainfuckShell

BrainfuckShell 使用方法：
``` shell
>python3 -m BFPCode
BF> help

exit    退出
reset   重置缓存
print   打印缓存
help    帮助
BF> ++++++++++[>+++++++>++++++++++>+++>+<<<<-] >++.>+.+++++++..+++.>++.<<+++++++++++++++. >.+++.------.--------.>+.>.
Hello World!

BF> exit
```

## BFPCode

通过 Brainfuck 实现加法器

``` python
import BFPCode # 导入 BFPCode库

s1, s2 = int(input("第一个数：")),int(input("第二个数：")) # 用户输入数据

l, _ = BFPCode.bfc("[>+<-]",[s1,s2]) # 调用 Brainfuck 计算加法

print(f"结果：{l[1]}") # 输出结果
```

等效的纯 Python 代码

``` python
s1, s2 = int(input("第一个数：")),int(input("第二个数：")) # 用户输入数据

l = s1 + s2 # 使用 Python 计算加法

print(f"结果：{l}") # 输出结果
```

## 总结：
brainfuck 成功的复杂化了代码，防止他人理解并修改你的代码

熟练运用 BFPCode 可以增强你在工作中的不可替代性（请做好挨打的准备）

---

进一步学习 Brainfuck 可以查看以下文章：https://baike.baidu.com/item/Brainfuck/1152785