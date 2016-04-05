####1. Object-C的类可以多重继承么？可以实现多个接口么？Category是什么？重写一个类的方式用继承好还是分类好？为什么？
Object-C的类不可以多重继承；可以实现多个接口，通过实现多个接口可以完成C++的多重继承；Category是类别，一般情况用分类好，用Category去重写类的方法，仅对本Category有效，不会影响到其他类与原有类的关系。

####2. #import 跟 #include 有什么区别，@class呢, #import<> 跟 #import "" 有什么区别？
import是Objective-C导入头文件的关键字，#include是C/C++导入头文件的关键字，使用#import头文件会自动只导入一次，不会重复导入，相当于#include 和 #pragma once；@class告诉编译器某个类的声明，当执行时，才去查看类的实现文件，可以解决头文件的相互包含；#import<>用来包含系统的头文件，#import ""用来包含用户头文件。

####3. 属性readwrite，readonly，assign，retain，copy，nonatomic 各是什么作用，在那种情况下用？
* readwrite 是可读可写特性；需要生成getter方法和setter方法时
* readonly 是只读特性，只会生成getter方法，不会生成setter方法；不希望属性在类外改变
* assign 是赋值特性，setter方法将传入参数赋值给实例变量；仅设置变量时
* retain 表示持有特性，setter方法将传入参数先保留，再赋值，传入参数的retaincount会+1;
* copy 表示赋值特性，setter方法将传入对象复制一份；需要完全一份新的变量时
* nonatomic 非原子操作，决定编译器生成的setter getter是否是原子操作，atomic表示多线程安全，一般使用nonatomic

####4. 写一个setter方法用于完成 @property (nonatomic,retain)NSString *name，写一个setter方法用于完成 @property(nonatomic，copy)NSString *name
-?(void)?setName:(NSString*)?str
{
[str?retain];
[name?release];
name?=?str;
}
-?(void)setName:(NSString?*)str
{
id?t?=?[str?copy];
[name?release];
name?=?t;
}

####5. 对于语句 NSString*obj = [[NSData alloc] init]；obj在编译时和运行时分别是什么类型的对象？
编译时是NSString的类型；运行时是NSData类型的对象

####6. 常见的Object-C的数据类型有哪些？和C的基本数据类型有什么区别？如：NSInteger 和 Int
Object-C的数据类型有NSString，NSNumber，NSArray，NSMutableArray，NSData等等，这些都是class，创建后便是对象。而C语言的基本数据类型int，只是一定字节的内存空间，用于存放数值；NSInteger是基本数据类型，并不是NSNumber的子类，当然也不是NSObject的子类。NSInteger是基本数据类型Int或者Long的别名(NSInteger的定义typedef long NSInteger)，它的区别在于，NSInteger会根据系统是32位还是64位来决定是本身是int还是Long。

####7. id 声明的对象有什么特性？
Id 声明的对象具有运行时的特性，即可以指向任意类型的Objcetive-C的对象

####8. Objective-C如何对内存管理的,说说你的看法和解决方法？
Objective-C的内存管理主要有三种方式ARC(自动内存计数)、手动内存计数、内存池。

1). (Garbage Collection)自动内存计数：这种方式和java类似，在你的程序的执行过程中。始终有一个高人在背后准确地帮你收拾垃圾，你不用考虑它什么时候开始工作，怎样工作。你只需要明白，我申请了一段内存空间，当我不再使用从而这段内存成为垃圾的时候，我就彻底的把它忘记掉，反正那个高人会帮我收拾垃圾。遗憾的是，那个高人需要消耗一定的资源，在携带设备里面，资源是紧俏商品所以iPhone不支持这个功能。所以"Garbage Collection"不是本入门指南的范围。  
**解决**: 通过alloc–initial方式创建的, 创建后引用计数+1, 此后每retain一次引用计数+1, 那么在程序中做相应次数的release就好了。  

2). (Reference Counted)手动内存计数：就是说，从一段内存被申请之后，就存在一个变量用于保存这段内存被使用的次数，我们暂时把它称为计数器，当计数器变为0的时候，那么就是释放这段内存的时候。比如说，当在程序A里面一段内存被成功申请完成之后，那么这个计数器就从0变成1(我们把这个过程叫做alloc)，然后程序B也需要使用这个内存，那么计数器就从1变成了2(我们把这个过程叫做retain)。紧接着程序A不再需要这段内存了，那么程序A就把这个计数器减1(我们把这个过程叫做release)；程序B也不再需要这段内存的时候，那么也把计数器减1(这个过程还是release)。当系统(也就是Foundation)发现这个计数器变成了0，那么就会调用内存回收程序把这段内存回收(我们把这个过程叫做dealloc)。顺便提一句，如果没有Foundation，那么维护计数器，释放内存等等工作需要你手工来完成。  
**解决**: 一般是由类的静态方法创建的，函数名中不会出现alloc或init字样，如[NSString string]和[NSArray arrayWithObject:]，创建后引用计数+0，在函数出栈后释放，即相当于一个栈上的局部变量。当然也可以通过retain延长对象的生存期。

3). (NSAutoRealeasePool)内存池：可以通过创建和释放内存池控制内存申请和回收的时机。  
**解决**: 是由autorelease加入系统内存池，内存池是可以嵌套的，每个内存池都需要有一个创建释放对，就像main函数中写的一样。使用也很简单，比如[[[NSString alloc]initialWithFormat:@”Hey you!”] autorelease]，即将一个NSString对象加入到最内层的系统内存池，当我们释放这个内存池时，其中的对象都会被释放。

####9. 原子(atomic)跟非原子(non-atomic)属性有什么区别?
1). atomic提供多线程安全。是防止在写未完成的时候被另外一个线程读取，造成数据错误
2). non-atomic: 在自己管理内存的环境中，解析的访问器保留并自动释放返回的值，如果指定了 nonatomic，那么访问器只是简单地返回这个值。