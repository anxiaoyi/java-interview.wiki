# Javassist - (Java bytecode engineering toolkit)

Javassist (JAVA programming ASSISTant) makes Java bytecode manipulation simple. It is a class library for editing bytecodes in Java; it enables Java programs to define a new class at runtime and to modify a class file when the JVM loads it.

### CtClass

```java
// create object in this way can avoid out of memory
ClassPool pool = new ClassPool(true);
// 
pool.appendClassPath(new LoaderClasspPath(ClassHelper.getCallerClassLoader(getClass())));
pool.importPackage(pkgName);
CtClass cls = pool.makeClass(name);
cls.addInterface(pool.get(ifceClass));
cls.addConstructor(CtNewConstructor.make("public " + method, cls));
cls.addField(CtField.make("private " + method, cls));
cls.addMethod(CtNewMethod.make("public " + method, cls));
Class<?> clzz = cls.toClass(ClassHelper.getCallerClassLoader(getClass()), JavassistCompiler.class.getProtectionDomain());
```

`ClassPool` 是 `CtClass` 的一个容器，主要方法如下:

|方法|说明|
|---|---|
|`appendClassPath`|添加一个目录或者 JAR 搜索路径|
|`importPackage`|添加一个让 `Javassist` 可以搜索的包路径，以便解析类|
|`makeClass`|定义一个新的 `public` 类|
|`get`|读取一组类文件并返回其引用|
|`getCtClass`|读取一个类文件并返回其引用|

`CtClass` 代表一个类，它从 `ClassPool` 中获取，主要方法如下:

|方法|说明|
|---|---|
|`addInterface`|添加一个接口|
|`addConstructor`|添加一个构造器|
|`addField`|添加字段|
|`addMethod`|添加方法|
|`toClass`|用指定的 `ClassLoader` 来将 `CtClass` 转为 `Class`|
|`getClassFile`|返回一个 `ClassFile`|

`ClassFile` 代表的是一个 `.class` 文件，主要方法如下:

|方法|说明|
|---|---|
|`setVersionToJava5`|设置 `major` 和 `minor` 版本到 Java 5|
|`getConstPool`|返回一个常量池表|

`CtNewConstructor` 包含了一系列创建 `CtConstructor` 的静态方法:

|方法|说明|
|---|---|
|`defaultConstructor`|创建一个默认公开构造器|
|`make`|创建一个构造器|

`CtField` 代表了一个字段:

|方法|说明|
|---|---|
|`getFieldInfo`|返回一个 `FieldInfo`|

`CtNewMethod` 包含了一系列创建 `CtMethod` 的静态方法:

|方法|说明|
|---|---|
|`make`|创建一个 `CtMethod`|
|`copy`|拷贝一个 `CtMethod`|

### Annotation

```java
javassist.bytecode.annotation.Annotation ja = new javassist.bytecode.annotation.Annotation(classFile.getConstPool(), pool.getCtClass(annotation.annotationType().getName()));

MemberValue memberValue = javassist.bytecode.annotation.Annotation.createMemberValue(cp, type);
if (memberValue instanceof BooleanMemberValue)
    ((BooleanMemberValue) memberValue).setValue((Boolean) value);
ja.addMemberValue(member.getName(), memberValue);

AnnotationsAttribute attribute = new AnnotationsAttribute(classFile.getConstPool(), AnnotationsAttribute.visibleTag);
attribute.addAnnotation(ja);

String fieldName = method.getName() + "Argument" + i;
CtField ctField = CtField.make("public " + type.getCanonicalName() + " " + fieldName + ";", pool.getCtClass(parameterClassName));
ctField.getFieldInfo().addAttribute(attribute);
ctClass.addField(ctField);
```

`Annotation` 代表了一个注解:

|方法|说明|
|---|---|
|`addMemberValue`|添加一个新的成员变量|

`AnnotationsAttribute` 代表了 `RuntimeVisibleAnnotations_attribute` 和 `RuntimeInvisibleAnnotations_attribute`:

|方法|说明|
|---|---|
|`addAnnotation`|添加一个注解|

`MemberValue` 代表的是在一个注解里面声明的成员变量的值，其有如下子类:

- `ArrayMemberValue`
- `BooleanMemberValue`
- `ByteMemberValue`
- `CharMemberValue`
- `ClassMemberValue`
- `DoubleMemberValue`
- `EnumMemberValue`
- `FloatMemberValue`
- `IntegerMemberValue`
- `LongMemberValue`
- `ShortMemberValue`
- `StringMemberValue`

### 注意

- **`pool.getCtClass`** 方法传入的是一个 **类的全称限定名**

### 工程

[Github - Javassist](https://github.com/anxiaoyi/java-interview/tree/master/javassist)

### 参考

- [Getting Started with Javassist](http://jboss-javassist.github.io/javassist/tutorial/tutorial.html)
- [Javassist - API](http://jboss-javassist.github.io/javassist/html/index.html)
- [Dubbo - JavassistCompiler](https://github.com/alibaba/dubbo/blob/master/dubbo-common/src/main/java/com/alibaba/dubbo/common/compiler/support/JavassistCompiler.java)
- [Dubbo - ClassGenerator](https://github.com/alibaba/dubbo/blob/master/dubbo-common/src/main/java/com/alibaba/dubbo/common/bytecode/ClassGenerator.java)
- [Dubbo - JValidator](https://github.com/alibaba/dubbo/blob/master/dubbo-filter/dubbo-filter-validation/src/main/java/com/alibaba/dubbo/validation/support/jvalidation/JValidator.java)
