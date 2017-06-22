# Cglib (Byte Code Generation Librar)

cglib - Byte Code Generation Library is high level API to **generate and transform Java byte code**. It is used by **AOP, testing, data access** frameworks to generate dynamic proxy objects and intercept field access.

### Enhancer

`Enhancer` 用来生成动态子类以开启方法拦截

|方法|说明|
|---|---|
|`setSuperClass`|生成的类将会继承这个父类|
|`create`|生成一个类|

```java
public static Person getPersonInstance() {
    Enhancer enhancer = new Enhancer();
    enhancer.setSuperclass(Person.class);
    enhancer.setCallback(new AroundAdvice());
    return (Person)enhancer.create();
}
```

### MethodInterceptor

用来提供 **around advice** 功能

```java
public class AroundAdvice implements MethodInterceptor {

    public Object intercept(Object o, Method method, Object[] objects, MethodProxy methodProxy) throws Throwable {
        System.out.println("Transcation begin ...");
        Object result = methodProxy.invokeSuper(o, new String[]{ "The changed arguments" });
        System.out.println("Transcation end ...");
        return result + " new content";
    }

}
```

### 工程

- [Github - Cglib](https://github.com/anxiaoyi/java-interview/tree/master/cglib)

### 参考

- [Spring AOP 实现原理与 CGLIB 应用](https://www.ibm.com/developerworks/cn/java/j-lo-springaopcglib/)
