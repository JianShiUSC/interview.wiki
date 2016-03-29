Welcome to the C Sharp interview wiki! 
####1. 静态成员和非静态成员的区别？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example01/Program.cs)  
静态变量使用 static 修饰符进行声明，在类被实例化时创建，通过类进行访问。不带有 static 修饰符声明的变量 称作 非静态变量，在对象被实例化时创建，通过对象进行访问。一个类的所有实例的同一静态变量都是同一个值，同一个类的不同实例的同一非静态变量可以是不同的。静态函数的实现里不能使用非静态成员，如非静态变量、非静态函数等。  
####2. const 和 static readonly 区别？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example02/Class1.cs)  
用const修饰符声明的成员叫常量，是在编译期初始化 并 嵌入到客户端程序  
用static readonly修饰符声明的成员依然是变量，只不过具有和常量类似的使用方法：通过类进行访问、初始化后不可以修改。但与常量不同的是这种变量是在运行期初始化。
####3. extern是什么意思？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example03/Program.cs)
extern修饰符用于声明由程序集外部实现的成员函数，经常用于系统API函数的调用（通过DllImport）。注意，和DllImport一起使用时要加上static修饰符，也可以用于对同一程序集不同版本组件的调用（用extern声明别名），不能与abstract修饰符同时使用。
####4. abstract是什么意思？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example04/Program.cs)
abstract修饰符可以用于类、方法、属性、事件和索引指示器（indexer），表示其为抽象成员。abstract不可以和static，virtual一起使用。声明为abstract成员可以不包括实现代码，但只要类中还有未实现的抽象成员（即抽象类），那么它的对象就不能被实例化，通常用于强制继承类必须实现某一成员。
####5. internal修饰符起什么作用？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example05/Program.cs)
internal修饰符可以用于类型或成员，使用该修饰符声明的类型或成员只能在同一程集内访问，接口的成员不能使用internal修饰符。值得注意的是，如果为internal成员加上了protected修饰符，这时的访问级别为internal 或 protected。只是看字面意思容易弄错，许多人认为internal protected 应该是 “只有同一个程序集中的子类可以访问”，但其实它表示“同一个程序集中的所有类，以及所有程序集中的子类都可以访问”。
####6. sealed修饰符是干什么的？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example06/Program.cs)
sealed修饰符表示密封。  
用于类时，表示该类不能再被继承，不能和abstract同时使用，因为这两个修饰符在含义上互相排斥。  
用于方法和属性时，表示该方法或属性不能再被重写，必须和override关键字一起使用，因为使用sealed修饰符的方法或属性肯定是基类中相应的虚成员。  
通常用于实现第三方类库时不想被客户端继承，或用于没有必要再继承的类以防止滥用继承造成层次结构体系混乱。恰当的利用sealed修饰符也可以提高一定的运行效率，因为不用考虑继承类会重写该成员。
####7. override 和 overload 的区别？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example07/Program.cs)
override表示重写，用于继承类对基类中虚成员的实现  
overload表示重载，用于同一个类中同名方法不同参数（包括类型不同或个数不同）的实现
####8. 什么是索引指示器？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example08/Program.cs)
实现索引指示器（indexer）的类可以像数组那样使用其实例后的对象，但与数组不同的是索引指示器的参数类型不仅限于int。简单来说，其本质就是一个含参数属性。
####9. new修饰符是起什么作用？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example09/Program.cs)
new修饰符与new操作符是两个概念。new修饰符用于声明类或类的成员，表示隐藏了基类中同名的成员。而new操作符用于实例化一个类型。new修饰符只能用于继承类，一般用于弥补基类设计的不足。new修饰符和override修饰符不可同时用在一个成员上，因为这两个修饰符在含义上互相排斥。
####10. this关键字的含义？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example10/Program.cs)
this是一个保留字，仅限于构造函数和方法成员中使用。在**类**的构造函数中出现，表示对正在构造的对象本身的引用；在**类**的方法中出现表示对调用该方法的对象的引用；在**结构**的构造函数中出现，表示对正在构造的结构的引用；在**结构**的方法中出现，表示对调用该方法的结果的引用。  
this保留字不能用于静态成员的实现里，因为这时对象或结构并未实例化。  
在C#系统中，this实际上是一个常量，所以不能使用this++这样的运算。this保留字一般用于限定同名的隐藏成员、将对象本身作为参数、声明索引访问器、判断传入参数的对象是否为本身。
####11. 可以使用抽象函数重写基类中的虚函数吗？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example11/Program.cs)
可以。需使用new修饰符显示声明，表示隐藏了基类中该函数的实现。或增加override修饰符，表示抽象重写了基类中该函数的实现。
####12. 密封类可以有虚函数吗？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example12/Program.cs)
可以，基类中的虚函数将隐式的转化为非虚函数，但密封类本身不能再增加新的虚函数。
####13. 什么是属性访问器？
属性访问器（Property Accessor），包括get访问器和set访问器，分别用于字段的读写操作。其设计目的主要是为了实现面向对象中的封装思想。根据该思想，字段最好设为private，一个精巧的类最好不要直接把字段设为公有提供给客户调用端直接访问。另外要注意属性本身并不一定和字段相联系。
####14. abstract 可以和 virtual 一起使用吗？可以和 override 一起使用吗？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example14/Program.cs)
abstract 修饰符不可以和 static、virtual 修饰符一起使用
abstract 修饰符可以和 override 一起使用，参见第11点
####15. 接口可以包含哪些成员？
接口可以包含属性、方法、索引指示器和事件，但不能包含常量、域、操作符、构造函数和析构函数，而且也不能包含任何静态成员。
####16. 类和结构的区别？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example16/Program.cs)
**类**：类是引用类型在**堆**上的分配，类的实例进行赋值只是复制了引用，都指向同一段实际对象分配的内存。类有构造函数和析构函数，类可以继承和被继承。  
**结构**：结构是值类型在**栈**上分配（虽然栈的访问速度比较堆要快，但栈的资源有限），结构的赋值将分配产生一个新的对象。结构没有构造函数，但可以添加。结构没有析构函数。结构不可以继承自另一个结构或被继承，但和类一样可以继承自接口。  
根据以上比较，我们可以得出，一些轻量级的对象最好使用结构，但数据量大或有复杂处理逻辑对象最好使用类。如：Geometry（GIS 里的一个概论，在 OGC 标准里有定义） 最好使用类，而 Geometry 中点的成员最好使用结构。
####17. 接口的多继承会带来哪些问题？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example17/Program.cs)
C# 中的接口与类不同，可以使用多继承，即一个子接口可以有多个父接口。但如果两个父成员具有同名的成员，就产生了二义性（这也正是 C# 中类取消了多继承的原因之一），这时在实现时最好使用显示的声明。
####18. 抽象类和接口的区别？
抽象类（abstract class）可以包含功能定义和实现，接口（interface）只能包含功能定义。抽象类是从一系列相关对象中抽象出来的概念，因此反映的是事物的内部共性；接口是为了满足外部调用而定义的一个功能约定，因此反映的是事物的外部特性。  
分析对象，提炼内部共性形成抽象类，用以表示对象本质，即“是什么”；为外部提供调用 或 功能需要扩充时 优先使用接口
####19. 别名指示符是什么？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example19/Program.cs)
通过别名指示符我们可以为某个类型起一个别名。主要用于解决两个命名空间内有同名类型的冲突或避免使用冗余的命名空间。别名指示符在所有命名空间最外层定义，作用域为整个单元文件。如果定义在某个命名空间内，那么它只在直接隶属的命名空间内起作用。
####20. 如何手工释放资源？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example20/Program.cs)
.NET平台在内存管理方面提供了GC（Garbage Collection），负责自动释放托管资源和内存回收的工作。但在以下两种情况需要我们手工进行资源释放：一、由于它无法对非托管资源进行释放，所以我们必须自己提供方法来释放对象内分配的非托管资源，比如你在对象的实现代码中使用了一个COM对象；  
二、你的类在运行时会产生大量实例（像GIS中的Geometry），必须自己手工释放这些资源以提高程序的运行效率。  
最理想的办法是通过实现一个接口显示的提供给客户调用端手工释放对象，System命名空间内有一个IDisposable接口，拿来做这事非常合适，省得我们自己再声明一个接口了。
####21. P/Invoke是什么？
在受控代码与非受控代码进行交互时会产生一个事务（transition），这通常发生在使用平台调用服务（Platform Invocation Services），即P/Invoke  
如调用系统的API或与COM对象打交道，通过System.Runtime.InteropServices命名空间。虽然使用Interop非常方便，但据估计每次调用事务都要执行10到40条指令，算起来开销也不少，所以我们要尽量少调用事务。如果非用不可，建议本着一次调用执行多个动作，而不是多次调用每次只执行少量动作的原则。
####22. StringBuilder 和 String 的区别？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example22/Program.cs)
String在进行运算时（如赋值、拼接等）会产生一个新的实例，而StringBuilder则不会。所以在大量字符串拼接或频繁对某一字符串进行操作时最好使用 StringBuilder，不要使用String。  
另外，对于String：  
* 它是引用类型，在堆上分配内存
* 运算时会产生一个新的实例
* String对象一旦生成不可改变（Immutable）
* 定义相等运算符（== 和 !=）是为了比较String对象的值（而不是引用）  

####23. explicit 和 implicit 的含义？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example23/Program.cs)
explicit 和 implicit 属于转换运算符，如用这两者可以让我们自定义的类型支持相互交换
explicit 表示显示转换，如从 A -> B 必须进行强制类型转换（B = (B)A）
implicit 表示隐示转换，如从 B -> A 只需直接赋值 （A = B）
隐式转换可以让我们的代码看上去更漂亮、更简洁易懂，所以最好多使用 implicit 运算符。不过，如果对象本身在转换时会损失一些信息（如精度），那么我们只能使用 explicit 运算符，以便在编译期就能警告客户调用端。
####24. params 有什么用？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example24/Program.cs)
params关键字在方法成员的参数列表中使用，为该方法提供了参数个数可变的能力。它只能出现一次并且不能在其后再有参数定义，之前可以。
####25. 什么是反射？[Link](https://github.com/JianShiUSC/interview/blob/master/Example/Example/Example25/Program.cs)
反射，Reflection，通过它我们可以在运行时获得各种信息，如程序集、模块、类型、字段、属性、方法和事件。通过对类型动态实例化后，还可以对其执行操作。简单来说就是用string可以在runtime为所欲为的东西，实际上就是一个.net framework内建的万能工厂。一般用于插件式框架程序和设计模式的实现，当然反射是一种手段可以充分发挥其能量来完成你想做的任何事情。