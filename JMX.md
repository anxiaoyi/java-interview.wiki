# JMX (Java Management Extensions)

一个可由 JMX 管理的资源可以是一个应用程序、一种实现、一个服务、一个设备、一个用户等，若要使一个 Java 对象称为一个可由 JMX 管理的资源，则必须创建一个名为 Managed Bean 或 MBean 的对象

## JMX API

JMX 的参考实现包含一个核心 Java 库，这个库位于 `javax.managemetn` 包和 JMX 编程中具有特定功能的其他包下。

### 1 创建 MBeanServer 实例

```java
public class MBeanServerFactory {
    public static MBeanServer createMBeanServer() {
        return createMBeanServer(null);
    }
}
```

### 2 注册 MBean 到 MBeanServer 中

```java
public interface MBeanServer extends MBeanServerConnection {
    public ObjectInstance registerMBean(Object object, ObjectName name)
        throws InstanceAlreadyExistsException, MBeanRegistrationException,
               NotCompliantMBeanException;
}
```

- **ObjectName**: 唯一标识一个 MBean 实例

### 3 根据条件匹配一组 MBean 实例

```java
public interface MBeanServer extends MBeanServerConnection {
    public Set<ObjectName> queryNames(ObjectName name, QueryExp query);
    public Set<ObjectInstance> queryMBeans(ObjectName name, QueryExp query);
}
```

### 4 调用 MBean 实例的任何方法

```java
public interface MBeanServer extends MBeanServerConnection {
    public Object invoke(ObjectName name, String operationName,
                         Object params[], String signature[])
        throws InstanceNotFoundException, MBeanException,
               ReflectionException;
}
```

### 5 设置/获得 MBean 实例的属性

```java
public interface MBeanServer extends MBeanServerConnection {
    public Object getAttribute(ObjectName name, String attribute)
        throws MBeanException, AttributeNotFoundException,
               InstanceNotFoundException, ReflectionException;
    public void setAttribute(ObjectName name, Attribute attribute)
        throws InstanceNotFoundException, AttributeNotFoundException,
               InvalidAttributeValueException, MBeanException,
               ReflectionException;
}
```

### 对象名称 ObjectName

对象名称是 `javax.management.ObjectName` 的实例。对象名称由域和键值对组成。域是一个字符串，也可以是空字符串。在对象的名称中，域后接一个分号，然后是一个或者多个键值对，一个对象名称中，同一个键只能出现一次。

一个有效的对象名称:

```
myDomain:type=Car,color=blue
```

`ObjectName` 实例可以有 0 个或多个键，使用如下代码创建一个 `ObjectName`:

```java
public class ObjectName implements Comparable<ObjectName>, QueryExp {
    public ObjectName(String name)
        throws MalformedObjectNameException {
        construct(name);
    }
}
```

### 标准 MBean

假设被管理的类的名字命名为 A，那么需要创建一个名字为 `AMBean` 的接口，`AMBean` 中应该罗列出在 `A` 中想要暴露出的方法的声明，然后让 `A` 继承 `AMBean` 接口。

之后利用 `MBeanServer` 创建一个 `MBean`:

```java
public interface MBeanServer extends MBeanServerConnection {
    public ObjectInstance createMBean(String className, ObjectName name)
        throws ReflectionException, InstanceAlreadyExistsException,
               MBeanRegistrationException, MBeanException,
               NotCompliantMBeanException;
}
```

然后就可以通过 `MBeanServer` 设置 `A` 的属性了，如:

```java
Attribute colorAttribute = new Attribute("Color", "blue");
mBeanServer.setAttribute(objectName, colorAttribute);
System.out.println(mBeanServer.getAttribute(objectName, "Color"));
```

也可以通过 `MBeanServer` 来调用 `A` 的方法:

```java
mBeanServer.invoke(objectName, "drive", null, null);
```

### 模型 MBean

标准 MBean 带来的最大缺点就是需要修改原有类，使用模型 `MBean` 就不需要这样了。与创建标准 `MBean` 类似，我们同样需要 `MBeanServer` 进行 `MBean` 的注册和管理，但是模型 `MBean` 应该通过如下方法创建 `MBean`，首先先创建 `ModelMBeanInfo` 信息:

```java
ModelMBeanInfo mBeanInfo = null;
ModelMBeanAttributeInfo[] attributes = new ModelMBeanAttributeInfo[1];
ModelMBeanOperationInfo[] operations = new ModelMBeanOperationInfo[2];
try {
    attributes = new ModelMBeanAttributeInfo("Color", "java.lang.String", "the color", true, true, false, null);
    operations[0] = new ModelMBeanAttributeInfo("getColor", "get color attribute", null, "java.lang.String", MBeanOperationInfo.ACTION, null);

    Descriptor setColorDesc = new DescriptorSupport(new String[] {
            "name=setColor",
            "descriptorType=operation",
            "class=" + MANAGED_CLASS_NAME,
            "role=operation"
        });
    MBeanParameterInfo[] setColorParams = new MBeanParameterInfo[] {
        new MBeanParameterInfo("new color", "java.lang.String", "new Color value")
    };
    operations[1] = new ModelMBeanOperationInfo("setColor", "set color attribute", setColorParams, "void", MBeanOperationInfo.ACTION, setColorDesc);

    mBeanInfo = new ModelMBeanInfoSupport(MANAGED_CLASS_NAME, null, attributes, null, operations, null);
} catch (Exception e) {
    e.printStackTrace();
}
```

`ModelMBeanInfo` 对象描述了将要由 `MBean` 实例暴露出的属性和方法。然后再创建 `RequiredModelMBean` 来创建模型 `MBean`:

```java
modelMBean = new RequiredModelMBean(mBeanInfo);
modelMBean.setManagedResource(new A(), "ObjectReference");
```

最后将其注册到 `MBeanServer` 中去:

```java
mBeanServer.registerMBean(modelMBean, objectName);
```

### 第三方库 Commons Modeler

Commons Modeler 库是 Apache 软件基金会的 Jakarta 项目的一部分，目的是使编写模型 MBean 更加方便。只需要编写一个 mbean 的描述符文件 (一个 XML 文档)，列出想要创建的 MBean 即可。

Commons Modeler makes the process of setting up JMX (Java Management Extensions) MBeans easier by configuring the required meta data using an XML descriptor. In addition, Modeler provides a factory mechanism to create the actual Model MBean instances.

### 参考

- [《深入剖析 Tomcat》]()
