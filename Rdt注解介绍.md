```javascript
@RdtId ---- 标识为id字段

@RdtBaseEntity ---- 标识为持久化类

@RdtBaseField ---- 标识持久化列的别名和列名
属性:
    property(string) 属性字段别名
    columnName(string) 列名
    
@RdtField  ---- 当前类属性字段对应持久化类的属性字段注解(用于匹配对应值后的更新/填充)
属性:
    property(string) 对应持久化类的属性字段 (若属性字段配置别名,则需使用别名值)
    target(class) 对应持久化类
    index(int) 索引,默认值为0,当前类中可存在基于target class的多组情形
    
@RdtFieldCondition ---- 当前类属性字段对应持久化类的属性条件字段注解(用于匹配对应值)
属性:
    property(string) 对应持久化类的属性字段 (若属性字段配置别名,则需使用别名值)
    target(class) 对应持久化类
    index(int) 索引,默认值为0,当前类中可存在基于target class的多组情形

@RdtFieldConditions(value(RdtFieldCondition[])) ---- 用于指定多个@RdtFieldCondition
@RdtFields(value(RdtField[])) ---- 用于指定多个@RdtField

@RdtRely ---- 用于根据字段类型值指定所对应的持久化类
属性:
   value(KeyTarget[]);  必须指定,其他注解依赖于class顺序作为相对应持久化类的字段值 
                        e.g {@KeyTarget(value = {"用户"}, target = User.class), 
                            @KeyTarget(value = "文章", target = Article.class)}
   nullType(class) 为空值时所对应的class
   unknowType(class) 未找到对应值时使用的class
   group(int) 默认值为0,该属性的第几组依赖配置描述,该属性可能被不同的字段所依赖,其值可能代表不同的含义,即可能存在多组
   valType(class) //描述key的值类型,默认为当前字段的类型,指定时会进行解析,如果字段是枚举类,未填写时会根据数字解析为对
   应的ordinal,反之根据name解析

@KeyTarget
属性:
     target(class) 对应的持久化类
     value(string[]) 处于该持久化类的类型值
     
@RdtRelys(value(RdtRely[])) ---- 用于指定多个@RdtRely

@RdtFieldRely  ---- （依赖于属性的类型值）当前类属性字段对应持久化类的属性字段注解(用于匹配对应值后的更新/填充)
属性:
    property(string) //依赖当前类的哪个字段别名,这个字段有相应值所对应的target类
    targetPropertys(string[]) //如果只有一个则说明所有类使用的为同一字段,反之依次按照target class的顺序为所对应字段
    nullTypeProperty(string) //null值所对应类使用的字段
    unknowTypeProperty(string) //未找到对应时的类所使用的字段
    group(int) //依赖property的第几组
    index(int)  //作为该组的索引

@RdtFieldConditionRely   --- 作为条件的注解,依赖于属性的类型值
属性: 同上

@RdtMany  --- 关系注解,多(集合、数组)对象(填充/文档型子数据更新时) 

@RdtOne   --- 关系注解，单对象(填充/文档型子数据更新时) 

```