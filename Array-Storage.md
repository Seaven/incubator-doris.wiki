# ClickHouse

Clickhouse支持的复合数据类型：

* array
* tuple（tuple只能在临时表中使用）
* 嵌套数据类型Nested

Clickhouse将所有的IO/网络输入输出流都包装成BlockStreamIO，对数据的保存和读取都是通过BlockStreamIO处理，一个Block中包括了(IColumn, IDataType, column name)，IColumn用于描述具体数据，IDataType用于数据类型的序列化/反序列化。


## Array

Array&lt;T&gt;, T可以是任意类型，包含数组类型。

> ClickHouse会自动检测数组元素,并根据元素计算出存储这些元素最小的数据类型。如果在元素中存在 NULL 或存在 Nullable 类型元素，那么数组的元素类型将会变成 Nullable。


Array中存储的数据包括两列：ArraySizes（Array长度，int），ArrayElements（连续的所有元素），相应的Array写入时，BlockStreamIO会分为两个，一个用于写入ArraySizes，一个用于写入ArrayElements。

Clickhouse可以支持多维嵌套的Array，比如二维的array，构成结构：

* array sizes;                      (sizes of top level arrays)
* array elements / array sizes;     (sizes of second level (nested) arrays)
* array elements / array elements;  (the most deep elements, placed contiguously)

但是没有在MergeTree引擎中实现，需要重写datatype的serialize/deserialize方法实现

一个Array的写入流程：

1. 根据column setting创建column写入流，由于array的数据流分为两类(sizes/element)，因此会相应创建出两个列存储数据
2. 序列化Array sizes & 写入sizes substream
3. 调用T类型的序列化方式写入elements substream


API上有Array push、append、pop等修改操作，MergeTree引擎的update数据操作(ALTER TABLE)会重写相关的整个data parts（代价相当大），不确定是否可以用与修改array、nest数据

> * Clickhouse的文档上看，string类型(相当于不限长度的varchar，且没有编码)实现和Array类似
> * 从Clickhouse的代码上看，写入array size列时，只写入了size，并没有对应行的offset，此处有offset效率是否会更高？

----

来源：
[https://clickhouse.yandex/docs/zh/data_types/array/](https://clickhouse.yandex/docs/zh/data_types/array/)
[https://www.v2ex.com/t/580396](https://www.v2ex.com/t/580396)

Array相关code：

```
dbms/src/DataTypes/DataTypeArray.cpp : 199
dbms/src/DataTypes/IDataType.h : 59
dbms/src/Storages/MergeTree/IMergedBlockOutputStream.cpp : 82
```

# Presto

Presto提供了一个数据存储的抽象层，实际的存储还是由底层的hive/Hbase...完成

存储单元：
 
 * Page： 多行数据的集合，包含多个列的数据，内部仅提供逻辑行，实际以列式存储，一个Page最大1MB，最多16*1024行数据。
 * Block：一列数据，根据不同类型的数据，通常采取不同的编码方式，每个Block对象是一个字节数组，存储一个字段的若干行。多个Block横切的一行是真实的一行数据。

![图片](https://agroup-bos.cdn.bcebos.com/5a89772e983e1b591fe78008dde36eac8b504bf5)


Presto提供了一个数据存储的抽象层，实际的存储还是由底层的hive/Hbase...完成

存储单元：
 
 * Page： 多行数据的集合，包含多个列的数据，内部仅提供逻辑行，实际以列式存储，一个Page最大1MB，最多16*1024行数据。
 * Block：一列数据，根据不同类型的数据，通常采取不同的编码方式，每个Block对象是一个字节数组，存储一个字段的若干行。多个Block横切的一行是真实的一行数据。

![图片](https://agroup-bos.cdn.bcebos.com/5a89772e983e1b591fe78008dde36eac8b504bf5)

Presto支持三种结构化的数据类型: 

* ARRAY：要求元素类型必须一致
* MAP：要求所有key的类型一致，所有的的Value类型一致（通过指定两个有序的array创建）
* ROW：表示为一行数据，元素类型可以不一致

AbstractArrayBlock是Presto中array存储单元的抽象结构，具体实现以ArrayBlock为例：
```
public class ArrayBlock
        extends AbstractArrayBlock
{
	//... 
    private final int arrayOffset;
    // Array元素个数
    private final int positionCount;
    // bitmap，标识是否为空元素
    private final boolean[] valueIsNull;
	// Array元素数据（可以指向IntArrayBlock, BlockByteArrayBlock等，实际核心是一个数组）
	private final Block values;
	
	// 每个Array数组的偏移
	private final int[] offsets;

	// 数据大小
    private volatile long sizeInBytes;
    // Block实例大小
    private final long retainedSizeInBytes;
    // .....
}
```

ArrayBlock中的values字段指向的数据，以IntArrayBlock为例，其组成字段：
```
public class IntArrayBlock
        implements Block
{
    // 用于key去重
    private final int arrayOffset;
    private final int positionCount;

    private final boolean[] valueIsNull;
    // 实际存储数据值
    private final int[] values;

    private final long sizeInBytes;
    private final long retainedSizeInBytes;
}    
```

MapBlock, RowBlock与ArrayBlock最大的区别在于values的类型上，其他字段大同小异

RowBlock的values定义为： 
```
private final Block[] values; 
```
由于Row中元素类型不同，因此是一个Block类型的数组，可以指向IntBlock, LongBlock等多个类型

而MapBlock中的字段为：
```
    private final Block keyBlock;
    private final Block valueBlock;
    // 用于key去重
    private HashTables hashTables;
```
分别记录keyBlock和valueBlock，两者指向的类型和ArrayBlock中的values一样（IntArrayBlock, ByteArrayBlock......，这也是Key/Value只能是一种类型的原因），


此外，Presto提供了connector接口，用于接入到实际的存储系统中。对接Hive的connector实现了三种：Parquet connector, ORC connector, RCFile connector。

以ORC connector为例，在写入ORC file时，会将Array结构拆分为两bu写：一部分为Array结构的长度，一部分为具体元素数据，具体序列化方式通过具体类型实现，最终会将size数据和元素数据合并依次写入到一个Block中（即size和数据在同一列）


来源：

[https://prestodb.io/docs/current/develop/types.html](https://prestodb.io/docs/current/develop/types.html)
[https://zhuanlan.zhihu.com/p/60813087](https://zhuanlan.zhihu.com/p/60813087)

相关code：
```
// https://github.com/prestodb/presto

// presto-spi:
// 内存中抽象数据类型
MapType.java
RowType.java
ArrayType.java

// block数据类型
ArrayBlock.java
IntArrayBlock.java
ByteArrayBlock.java
RowBlock.java
MapBlock.java

// presto-orc：
ORCWrite.java
ListColumnWriter.java
```

# Druid

Druid的数据模型包括：时间戳，维度列，指标列。其中维度列支持 arrays of Strings，

与Clickhouse，Presto的方式不同，Druid的解析维度列通过DimensionSpec指定解析方式。


来源：
[https://github.com/apache/druid/issues/7525](https://github.com/apache/druid/issues/7525)
