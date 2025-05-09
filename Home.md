## 特性其实也是类，特性都是配合反射来使用，通过反射拿到特性的对象，然后通过特性对象拿到特性中的属性，或者执行特性中的方法。

## 自定义特性：
1. 定义一个从 System.Attribute 派生的特性类，特性类的名字以 "Attribute" 结尾，但在代码中应用时，这个后缀是可以省略的。
2. 可以用[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method, AllowMultiple = false, Inherited = true)]标记这个特性类，[AttributeUsage(...)]：这是一个内置特性，用于指定自定义特性的使用范围（例如，只能应用于类或方法）；以及是否允许在同一目标上多次应用该特性；以及特性可以从基类继承到派生类。
3. 构造函数：用于设置特性的必要参数。

3. public object[] GetCustomAttributes(bool inherit)：获取type的自定义特性，inherit表示是否所有从类或接口继承来的自定义特性。

3. [CallerMemberName]特性：用于自动获取调用方法的成员名称。当一个方法参数被标记为[CallerMemberName]时，编译器会自动生成代码，将调用该方法的成员（如方法名或属性名）传递给该参数。这在日志记录和调试中非常有用，因为它可以自动记录调用代码的位置，而无需手动传递方法名。

3. [TypeConverter(typeof(数据类型))]：为属性指定一个类型转换器，类型转换器能将属性的值转化成其它的数据类型。

3. BrowsableAttribute ：描述是否一个属性或事件应该被显示在属性浏览器里。

3. CategoryAttribute ：描述一个属性或事件的类别，当使用类别的时候，属性浏览器按类别将属性分组。

3. DescriptionAttribute ：当用户在属性浏览器里选择属性的时候，description里指定的文本会显示在属性浏览器的下边，向用户显示属性的功能。

3. SerializableAttribute：表示类可以序列化。 此类不能被继承。
