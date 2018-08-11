## OC的类和元类

###  进一步熟悉内存机制

```
NSString *str = [[NSString alloc] initWithString:@"This is a string"];
```
常说的实例对象其实是指向对象内存地址的指针。
![实例对象.png](http://oc98nass3.bkt.clouddn.com/15112506999252.png)

### 命名规范

OC的方法名可能很长，但是是为了避免歧义，在命名方面，先要保证表达清楚，没有歧义，然后再考虑长度优化。

### 进一步理解消息转发机制

OC是一门极其动态语言，在编译器定义好的方法在运行期系统会查找、调用某方法的实现代码，才能真正确定所调用的方法，如果类无法立即响应某个Selector，就会启动消息转发流程。

1. objc_msgSend传递消息
![objc_msgSend](http://oc98nass3.bkt.clouddn.com/15112512635482.png)

```
id returnValue = [someObject messageName: parameter];
```
消息传递调用的核心函数叫做objc_msgSend，编译器会把刚才的方法转换成：
```
id returnValue = objc_msgSend(someObject, @selecor(messageName:), parameter);
```
在`objc_msgSend()`方法中，主要通过以下步骤来查找和调用函数：
根据对象obj找到对象类中存储的函数列表methodLists。
再根据SEL@selector(doSth)在`methodLists`中查找对应的函数指针`method_imp`。
根据函数指针`method_imp`调用响应的函数。

`old_method_list`结构体:
```
struct old_method_list {
    void *obsolete;        //废弃的属性
    int method_count;    //方法的个数
    /* variable length structure */
    struct old_method method_list[1];    //方法的首地址
};
```
`old_method`结构体:
```
struct old_method {
    SEL method_name;    //函数的SEL
    char *method_types;        //函数的类型
    IMP method_imp;        //函数指针
};
```
obj->isa(Class类型) obj对象通过isa属性拿到对应的Class
Class->methodLists(old_method_list类型) Class通过methodLists属性拿到存放所有方法的列表
old_method_list->old_method 在old_method_list中通过SEL查找到对应的old_method
old_method->method_imp(IMP类型) old_method通过method_imp属性拿到函数指针
method_imp->调用函数 通过函数指针调用函数
`objc_msgSend`函数会根据接受者和Selector的类型来调用适当的方法，如果找到与Selector名称相符的方法名，就跳转到该方法的实现代码，如果没有就沿着继承体系继续向上查找，如果还是找不到，就执行消息转发。

2. 消息转发
2.1 “动态方法解析”(`dynamic method resolution`) 查看所属的类是否能动态添加方法，已处理当前的未知选择子（unknown selector）.
2.2 “完整的消息转发机制”（`full forwatding mechanism`）请接受者看看有没有其他对象能处理这个消息，如果可以就把消息转发给那个对象，如果没有”备援接受者”（`replacement receiver`）则启动完整的消息转发机制，运行期系统会把消息有关的全部细节封装到`NSInvocation`对象中，给receiver最后一次机会，设法解决这条未处理的消息.
![消息转发](http://oc98nass3.bkt.clouddn.com/15112511322781.png)
`Selector`是方法选择器，里面存放的是方法的名字。对应方法的映射列表。
`objc_msgSend`函数会一句及守着与Selector的类型来调用适当的方法，他会在方法接受者所属类中搜寻方法列表，如果找到了与Selector名称相符的方法。

3. Method Swizzing
使用`method_exchangeImplemetations`(`originalMethod, swappedMethod`);实现运行时的`Selector`交换
![methodSwizzing](http://oc98nass3.bkt.clouddn.com/15112511121054.png)

### 五、 类和元类

#### 1. 理解类

比起类，可能对象的概念更熟悉一点，这是对象的定义：
![对象的结构体](http://oc98nass3.bkt.clouddn.com/15112508168734.png)

你会发现有一个定义成`Class`类型的`isa`，这是实例对象用以表明其所属类型的，指向`Class`对象的指针。通过`Class`搭建了类的继承体系(`class hirerarchy`)。


其实类也是对象，打开定义的头文件，发现是用一个结构体来存储类的信息。

![类的结构体](http://oc98nass3.bkt.clouddn.com/15112508358881.png)
```
typedef struct objc_class *Class;
struct objc_class {
    Class isa; // 指向metaclass 
    Class superclass;  // 指向父类Class
    const char *name;  // 类名
    uint32_t version;  // 类的版本信息
    uint32_t info;        // 一些标识信息，标明是普通的Class还是metaclass
    uint32_t instance_size;        // 该类的实例变量大小(包括从父类继承下来的实例变量);
    struct old_ivar_list *ivars;    //类中成员变量的信息
    struct old_method_list **methodLists;    类中方法列表
    Cache cache;    查找方法的缓存，用于提升效率
    struct old_protocol_list *protocols;  // 存储该类遵守的协议 
}
```
类的结构体存放着该类的信息：类的方法列表，实例变量，协议，父类等信息。
每个类的`isa`指针指向该类的所属类型元类(`metaClass`),用来表述类对象的数据。每个类仅有一个类对象，而每个类对象仅有一个与之相关的”元类”。
比如一个继承`NSObjct`名叫SomeClass的类，其继承体系如下:
![类的继承体系](http://oc98nass3.bkt.clouddn.com/15112508819933.png)
在`Objective-C`中任何的类定义都是对象。即在程序启动的时候任何类定义都对应于一块内存。在编译的时候，编译器会给每一个类生成一个且只生成一个”描述其定义的对象”,也就是水果公司说的类对象(`class object`),它是一个单例(`singleton`).
因此,程序里的所有实例对象(`instance object`)都是在运行时由`Objective-C`的运行时库生成的，而这个类对象(`class object`)就是运行时库用来创建实例对象(`instance object`)的依据。

[Programming with Objective-C](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/DefiningClasses/DefiningClasses.html)的说法就是：`Classes Are Blueprints for Objects`,  类是对象的抽象设计图。

#### 2. 查询类型信息
有时候会需要查询一个"objct"对象的所属的类，有人会这样写：
```
id objct = /* ... */
if ([objct class] == [SomeClass class]) {
	//objct is an instance of SomeClass.
}
```
其实`Objective-C`中提供了专门用于查询类型信息的方法，由于`runtime`在运行时的动态性，对于对象所属类的查询，建议使用`isKindOfClass`和`isMemberOfClass`,因为某些对象可能实现了消息转发功能，从而判断可能不准确.

#### 3. 理解元类（``meta class``）
为了调用类里的方法，类的isa指针必须指向包含这些类方法的类结构体。
这就引出了元类的定义：元类是类对象的类。
简单说就是：
当你给对象发送消息时，消息是在寻找这个对象的类的方法列表。
当你给类发消息时，消息是在寻找这个类的元类的方法列表。
元类是必不可少的，因为它存储了类的类方法。每个类都必须有独一无二的元类，因为每个类都有独一无二的类方法。

####  4."元类的类”
元类，就像之前的类一样，它也是一个对象。你也可以调用它的方法。自然的，这就意味着他必须也有一个类。
所有的元类都使用根元类（继承体系中处于顶端的类的元类）作为他们的类。这就意味着所有`NSObject`的子类（大多数类）的元类都会以`NSObject`的元类作为他们的类
根据这个规则，所有的元类使用根元类作为他们的类，根元类的元类则就是它自己。也就是说基类的元类的`isa`指针指向他自己。
关于这两点，原文是这样描述的：

**A metaclass is an instance of the root class's metaclass; the root   metaclass is itself an instance of the root metaclass.**

所谓的元类就是根类的元类的一个实例。

第二点： **And the root metaclass's superclass is the root class**，就说名 `根元类` (Root Class meta)的父类是 `根类` (Root Class class).可以看到图中的 `根元类` (Root Class meta)的superclass是指向 `根类` (Root Class class)的。

![类的图解.png](http://upload-images.jianshu.io/upload_images/225323-e6115d1e3d6d0e86.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


#### 5.类和元类的继承
类用`super_class`指针指向了超类，同样的，元类用`super_class`指向类的`super_class`的元类。
说的更拗口一点就是，根元类把它自己的基类设置成了`super_class`。
在这样的继承体系下，所有实例、类以及元类（`meta class`）都继承自一个基类。
这意味着对于继承于`NSObject`的所有实例、类和元类，他们可以使用`NSObject`的所有实例方法，类和元类可以使用`NSObject`的所有类方法
这些文字看起来莫名其妙难以理解，可以用一份图谱来展示这些关系：
![类和元类](http://oc98nass3.bkt.clouddn.com/15112504019864.jpg)

如上图，对象是由按照类所定义的各个属性和方法“制造”的，类作为对象的模板，也可看成是对象。正如工厂里面的模子也是要专门制作模子的机器生产，`元类` (`meta class`)就是设计、管理 `类` (class)的角色。所以图上直观的表现出类和元类平行的父类链，表明实例方法和类方法都是并行继承的，每个对象都响应了根类的方法。

### 注意点

需要弄清的有两点：

 1. 所谓的元类就是根类的元类的一个实例，而根元类的实例就是它自己。
 2. 根元类的父类是根类。

### 类方法和实例方法

#### 类方法

以`+`开头的方法是类方法。Objc中的类方法类似Java中的static静态方法，它是属于类本身的方法，不属于类的某一个实例对象，所以不需要实例化类，用类名即可使用，是将消息发送给类：

类方法可以独立于对象而执行，所以在其他的语言里面类方法有的时候被称为静态方法。

1. 类方法可以调用类方法。
2. 类方法不可以调用实例方法，但是类方法可以通过创建对象来访问实例方法。
3. 类方法不可以使用任何实例变量。但是类方法可以使用`self`，因为`self`不是实例变量。
4. 类方法作为消息，可以被发送到类或者对象里面去（实际上，就是可以通过类或者对象调用类方法的意思）。

#### 实例方法

以`-`开头的方法是实例方法。它属于类的某一个或某几个实例对象，即类对象必须实例化后才可以使用的方法，将消息发送给实例对象：

#### `self`到底是什么

`self`的规则大家需要记住下面的规则：

1. 实例方法里面的`self`，是对象的首地址。
2. 类方法里面的`self`，是`Class`.

尽管在同一个类里面的使用`self`，但是`self`却有着不同的解读。在类方法里面的`self`，可以翻译成`class self`；在实例方法里面的`self`，应该被翻译成为`object self`。在类方法里面的`self`和实例方法里面的`self`有着本质上的不同，尽管他们的名字都叫`self`。

#### 类方法和实例方法认知的误区

1. 类方法常驻内存，所以比实例方法效率高，类方法效率高但占内存
答：事实上，方法都是一样的，在加载时机和占用内存上，静态方法和实例方法是一样的，在类型第一次被使用时加载。调用的速度基本上没有差别。

2. 类方法分配在堆上，实例方法分配在栈上。
答：事实上，所有的方法都不可能分配在堆栈区，方法作为二进制代码是存储在内存的程序代码区，这个内存区域是不可写的。

#### 其他注意

* 实例方法需要先创建实例才可以调用，比较麻烦，静态方法不用，比较简单。
* **静态方法是静态绑定到子类，不是被继承。**
* 一般使用频繁的方法用静态方法，用的少的方法用动态的。静态的速度快，占内存。动态的速度相对慢些，但调用完后，立即释放，可以节省内存，可以根据自己的需要选择是用动态方法还是静态方法。
* 静态方法修改的是类的状态，而对象修改的是各个对象的状态。
* **类的实例调用是在类的生命周期中存在，当类没有了以后，对应的实例也就没有了，对应的方法也就没有了**。静态类不然，只要你引用了那个静态类的命名空间，它就会一直存在，直到我们退出系统。

## 分类(category)

### 概念

分类（Category）是OC中的特有语法，它是表示一个指向分类的结构体的指针。原则上它只能增加方法，不能增加成员（实例）变量。具体原因看源码组成:

### Category源码：

Category 是表示一个指向分类的结构体的指针，其定义如下：

```objc
typedef struct objc_category *Category;
struct objc_category {
  char *category_name                          OBJC2_UNAVAILABLE; // 分类名
  char *class_name                             OBJC2_UNAVAILABLE; // 分类所属的类名
  struct objc_method_list *instance_methods    OBJC2_UNAVAILABLE; // 实例方法列表
  struct objc_method_list *class_methods       OBJC2_UNAVAILABLE; // 类方法列表
  struct objc_protocol_list *protocols         OBJC2_UNAVAILABLE; // 分类所实现的协议列表
}
```

通过上面我们可以发现，这个结构体主要包含了分类定义的实例方法与类方法，其中instance_methods 列表是 objc_class 中方法列表的一个子集，而class_methods列表是元类方法列表的一个子集。但这个结构体里面，**没有属性列表**。

1. 分类是用于给原有类添加方法的,因为分类的结构体指针中，没有属性列表，只有方法列表。所以< 原则上讲它只能添加方法, 不能添加属性(成员变量),实际上可以通过其它方式添加属性> ;
2. 分类中的可以写@property, 但不会生成setter/getter方法, 也不会生成实现以及私有的成员变量（编译时会报警告）;我们知道在一个类中用@property声明属性，编译器会自动帮我们生成_成员变量和setter/getter，但分类的指针结构体中，根本没有属性列表。 x以在分类中用@property声明属性，既无法生成_成员变量也无法生成setter/getter。
因此结论是：我们可以用@property声明属性，编译和运行都会通过，只要不使用程序也不会崩溃。但如果调用了_成员变量和setter/getter方法，报错就在所难免了。
3. 可以在分类中访问原有类中.h中的属性;
4. 如果分类中有和原有类同名的方法, 会优先调用分类中的方法, 就是说会忽略原有类的方法。**所以同名方法调用的优先级为 分类 > 本类 > 父类。因此在开发中尽量不要覆盖原有类**;
5. **如果多个分类中都有和原有类中同名的方法,那么调用该方法的时候执行谁由编译器决定；编译器会执行最后一个参与编译的分类中的方法**。

### 分类格式：

```objc
@interface 待扩展的类（分类的名称）
@end

@implementation 待扩展的名称（分类的名称）
@end
```

### Runtime手动添加变量setter/getter方法

```objc
#import <objc/runtime.h>

//定义一个key值
static NSString *nameWithSetterGetterKey = @"nameWithSetterGetterKey"; 

@implementation Programmer (Category)

//运行时实现setter方法
- (void)setNameWithSetterGetter:(NSString *)nameWithSetterGetter {
        objc_setAssociatedObject(self, &nameWithSetterGetterKey, nameWithSetterGetter, OBJC_ASSOCIATION_COPY);
}

//运行时实现getter方法
- (NSString *)nameWithSetterGetter {
    return objc_getAssociatedObject(self, &nameWithSetterGetterKey);
}

@end
```

`objc_setAssociatedObject`方法的策略，一般对象使用`OBJC_ASSOCIATION_RETAIN_NONATOMIC`，Block、NSString类型使用`OBJC_ASSOCIATION_COPY_NONATOMIC`

```objc
typedef OBJC_ENUM(uintptr_t, objc_AssociationPolicy) {
    OBJC_ASSOCIATION_ASSIGN = 0,           /**< Specifies a weak reference to the associated object. */
    OBJC_ASSOCIATION_RETAIN_NONATOMIC = 1, /**< Specifies a strong reference to the associated object. 
                                            *   The association is not made atomically. */
    OBJC_ASSOCIATION_COPY_NONATOMIC = 3,   /**< Specifies that the associated object is copied. 
                                            *   The association is not made atomically. */
    OBJC_ASSOCIATION_RETAIN = 01401,       /**< Specifies a strong reference to the associated object.
                                            *   The association is made atomically. */
    OBJC_ASSOCIATION_COPY = 01403          /**< Specifies that the associated object is copied.
                                            *   The association is made atomically. */
};
```

## 类扩展(extension)

### 类扩展格式

```objc
@interface ClassName ()
//私有属性
//私有方法（如果不实现，编译时会报警,Method definition for 'XXX' not found）
@end
```

### 类扩展作用

* 为一个类添加额外的原来没有变量，方法和属性
* 一般的类扩展写到.m文件中
* 一般的私有属性写到.m文件中的类扩展中

### 类扩展和分类的区别

* ① 类别（分类）中原则上只能增加方法（能添加属性的的原因只是通过runtime解决无setter/getter的问题而已）；
* ② 类扩展不仅可以增加方法，还可以增加实例变量（或者属性），**只是该实例变量默认是@private类型的（用范围只能在自身类，而不是子类或其他地方）**"{}"内部变量是@protected；
* ③ 类扩展中声明的方法没被实现，编译器会报警，但是类别（分类）中的方法没被实现编译器是不会有任何警告的。**这是因为类扩展是在编译阶段被添加到类中，而类别是在运行时添加到类中。** 
* ④ 类扩展不能像类别（分类）那样拥有独立的实现部分（@implementation部分），也就是说，类扩展所声明的方法必须依托对应类的实现部分来实现。
* ⑤ **定义在 .m 文件中的类扩展方法为私有的，定义在 .h 文件（头文件）中的类扩展方法为公有的**。类扩展是在 .m 文件中声明私有方法的非常好的方式。


### .(点）和->（箭头）

.(点）和->（箭头）的区别了：

* .(点语法）是访问类的属性，本质是调用set、get方法。
* ->是访问成员变量，但成员变量默认受保护，所以常常报错，手动设为public即可解决

## isa指针

实例对象的isa指针指向类对象，类对象的isa指针指向元类对象，当p调用run方法时，类对象的isa指针找到类对象的isa指针，然后在类对象中查找对象方法，如果没有找到，就通过类对象的superclass指针找到父类对象，接着去寻找run方法。

## 总结

1. 任何直接或间接继承了`NSObject`的类，它的实例对象 (`instacne object`)中都有一个`isa`指针，指向它的类对象(`class object`)。这个类对象(`class object`)中存储了关于这个实例对象(`instace object`)所属的类的定义的一切：包括变量，方法，遵守的协议等等。
2. `NSObject`的`isa`指针指向所述的类，而类对象(`class object`)的`isa`指针指向元类对象(`metaClass object`),类对象包含了类的实例变量、实例方法的定义，是用来描述该类的对象的信息;元类对象中包含了类的类方法的定义，是用来描述类的信息（类名，版本，类方法）.
3. 元类(`meta class`)是`Class`对象的类。每个类（`Class`）都有自己独一无二的元类（每个类都有自己第一无二的方法列表）。这意味着所有的类对象都不同。所有的元类使用基类的元类作为自己的基类，对于顶层基类的元类也是一样，只是它指向自己而已。
4. 理解类与元类的关系有利理解OC面向对象的思想，了解类的继承关系。对类这个概念更加熟悉。



### 参考阅读

1. [Objective-C特性：Runtime](http://www.jianshu.com/p/25a319aee33d)
2. [Effective Objective C 2.0](https://book.douban.com/subject/25829244/)
3. [Objective-C Runtime](http://tech.glowing.com/cn/objective-c-runtime/)
4. [Objective-C 中的元类（meta class）是什么？](http://ios.jobbole.com/81657/)
5. [Classes and metaclasses](http://www.sealiesoftware.com/blog/archive/2009/04/14/objc_explain_Classes_and_metaclasses.html) 这篇文章主要为我们阐述在OC面向对象思想中，对象，类和元类的关系，类作为对象的角度去看OC是如何管理对象、类、元类之间的关系的。
6. [Objective-C中的实例方法、类方法、Category、Protocol | 程序员说](http://www.devtalking.com/articles/method-category-protocol/)
7. [iOS分类(category),类扩展(extension)—史上最全攻略 - 简书](https://www.jianshu.com/p/9e827a1708c6)