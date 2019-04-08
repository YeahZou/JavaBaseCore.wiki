# 定义
Java的反射使得我们可以在运行时（runtime）获得任何一个类的字节码。
Class类，RTTI，
Class clazz = UserVo.class;  
UserVo userVo = (UserVo)clazz.newInstance();
newInstance()方法调用的是类的无参构造函数，所以类要显式声明一个无参构造函数。  
