# ResourceBundle

## 文件命名规范

基本格式:

```
basename_languagecode_country_code
```

如:

```
ButtonLabel
ButtonLabel_de
ButtonLabel_en_GB
ButtonLabel_zh_cn
ButtonLabel_zh_tw
```

## 获取 `Bundle`

```java
ResourceBundle introLabels =
    ResourceBundle.getBundle("com.zk.util.LocalStrings", currentLocale);
```

### 使用 `Maven` 时 `ResourceBundle` 的放置位置

![](assets/ResourceBundle/17-06-26-11:37:18_622_297.png)

## native2ascii

使用 `native2ascii` 工具将 `origin.properties` 转为 `origin_zh_cn.propereis`:

```
native2ascii -encoding utf8 origin.properties origin_zh_cn.properties
```

`origin.properties` 的文件内容:

```
hello=你好
```

`origin_zh_cn.properties` 的文件内容:

```
hello=\u4f60\u597d
```

### 参考

- [ResourceBundle](https://docs.oracle.com/javase/tutorial/i18n/resbundle/concept.html)
- [读取配置文件 ResourceBundle和Properties 详解](http://zlf3865072.iteye.com/blog/2068073)
