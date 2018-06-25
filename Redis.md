# Redis

标签： DB

---

<!-- TOC -->

- [Redis](#redis)
    - [1. 数据结构与对象](#1-数据结构与对象)
        - [1.1 简单动态字符串-SDS](#11-简单动态字符串-sds)
            - [为什么要用SDS？](#为什么要用sds)
        - [1.2 链表](#12-链表)
        - [1.3 字典](#13-字典)
            - [解决键冲突：](#解决键冲突)
            - [**扩容（收缩）和rehash**](#扩容收缩和rehash)
        - [1.4 跳跃表](#14-跳跃表)

<!-- /TOC -->

---
## 1. 数据结构与对象
### 1.1 简单动态字符串-SDS
Redis是由C语言编写的，但Redis没有直接使用C语言传统的字符串表示，而是自己构建了一种叫做简单动态字符串（simple dynamic string, SDS）的抽象类型，除了用来保存字符串外，SDS还被用作缓冲区，如AOF缓冲区。
当你在redis客户端执行命令：

    redis>SET msg "hello world"
    OK

那么Redis将会创建一个新的键值对，而这个键值对的键"msg"和键值对的值"hello world"底层实现就是保存了字符串的SDS。

SDS定义
: 
```
struct sdshdr{
        int len; //记录buf数组中已使用的字节的数量
        int free; //记录buf数组中未使用的字节的数量
        char buf[]; //保存字符串char的数组
    }
``` 
SDS的结构其实就是一个字节数组，如字符串"redis"，那么buf就是一个保存了['r','e','d','i','s','\0']的char数组（'\0'是C语言的一个惯例，redis遵守这个惯例是为了直接重用C库里的一些字符串函数）

####为什么要用SDS？
C语言使用的字符串方式，并不能满足Redis对字符串安全性、效率以及功能的要求。

1. **常数复杂度获取字符串长度**：C获取字符串长度复杂度为O(*N*)，而SDS保存了len属性，获取字符串长度复杂度为O(1)
 
2. **杜绝缓冲区溢出**：C字符串不记录自身长度带来的另一个问题就是容易造成缓冲区溢出，例如内存中紧邻的s1-"redis"和s2-"mongo"，如果此时执行`strcat(s1,"cluster")`，且没有在此之前为s1分配足够的空间，那么s2保存的内容将被意外的修改。与C不同，当SDS的API需要对SDS进行修改时，API会先检查SDS的空间是否满足修改所需，不满足的话，API会自动将SDS的空间扩展至所需修改的大小，然后再进行实际的修改，所以SDS不需要手动修改SDS的空间大小，也不会出现缓冲区溢出问题。

3. **减少修改字符串时带来的内存重分配次数**：C在每次进行字符串修改时（增长或缩短），总要进行一次内存重分配操作，而内存重分配涉及复杂的算法，并且可能需要执行系统调用，所以比较耗时。为了避免这个缺陷，SDS通过未使用空间接触字符串长度和底层数组长度的关联。buf的数组长度可能包含未使用的字节，由free属性记录。实际上SDS用未使用空间实现了两种优化策略。
 3.1 **空间预分配**：当SDS的API对一个SDS进行修改，并且需要对SDS进行空间扩展的时候，程序不仅会为SDS分配修改所必须的空间，还会分配额外的未使用空间。若修改后的SDS长度（len属性）小于1MB，那么分配和len属性同样大小的未使用空间，即buf的实际长度为`len+len+1byte`;若长度大于1MB，那么程序会分配1MB的未使用空间，即buf的实际长度为`lne+1MB+1byte`。
 3.2 **惰性空间释放**：执行字符串缩短操作后，SDS并不会立即释放多余的空间，而是保留作为未使用空间，以减少内存重分配操作，并未将来可能的增长提供优化。当然SDS也提供主动释放空间的API。

4. **二进制安全**：C以"\0"为结尾标记，若有使用此特殊字符的字符串，则无法用C字符串保存。而SDS虽然保留了C以"\0"结尾的惯例，但并不以此来识别字符串是否结束，可以说数据在写入SDS是什么样的，它被读取出来就是什么样的。因此二进制安全的SDS可以保存任意格式的二进制数据。

5. **兼容部分的C字符串函数**
 
### 1.2 链表
链表提供了高效的节点重排能力，以及顺序性节点的访问方式，并且可以通过增删节点来灵活地调整长度。Redis中的列表键的底层实现之一就是链表。当一个链表键包含了较多元素，又或者列表中包含的元素都是较长的字符串时，Redis就会使用链表作为列表键的底层实现。（实际上链表还被广泛用于实现Redis的各种功能，比如发布与订阅、慢查询、监视器等）

    redis>LLEN integers
    (integer) 1024
    redis>LRANGE integers 0 3
    1)"1"
    2)"2"
    3)"3"
    
integers列表键底层实现就是一个链表，每个节点都保存了一个整数值。

Redis链表的实现
: 每个链表节点都包含了指向prev和next的两个指针，同时还有保存节点值的value指针。
```
    typedef struct listNode{
        struct listNode *prev;
        struct listNode *next;
        void *value;
    }listNode;
```
Redis list结构
: list结构为链表提供了表头指针，表尾指针，以及链表长度计数器len，这么做的好处是获取prev和next节点、获取head和tail节点、获取链表长度的时间复杂度均为O(1)。此外还提供了三个特定函数。
```
    typedef struct list{
        listNode *head;
        listNode *tail;
        unsigned long len;
        void *(*dup)(void *ptr);
        void *(*free)(void *ptr);
        int *(*match)(void *ptr,void *key);
    }list;
```
### 1.3 字典
字典，又称为符号表(symbol table)、关联数组(associative array)或映射(map)，是一种用于保存键值对的抽象数据结构。字典中的每个键都是独一无二的，程序可以在字典中通过键查找与之关联的值，或进行更新删除等操作。Redis的数据库就是使用字典来作为底层实现的。例如：

    redis>SET msg "hello world"
    OK

在数据库中创建了一个键为"msg",值为"hello world"的键值对，保存在字典中。
除了用来表示数据库外，字典还是**哈希键**的底层实现之一。

    redis>  HMSET user name "kendall" sex "man"
    OK
    redis>  HGETALL user
    1) "name"
    2) "kendall"
    3) "sex"
    4) "man"
    
`user`就是一个一个包含2个键值对的哈希键。

Redis的字典使用哈希表作为底层实现，一个哈希表可以有多个哈希表节点，而每个哈希表节点就保存了字典中的一个键值对。

哈希表
: 
```
typedef struct dictht{
    dictEntry **table;
    unsigned long size;
    unsigned long sizemask;//哈希表大小掩码，总是等于size-1，用于计算索引值
    unsigned long used;
}dictht;
```
`table`是一个数组，数组中的每一个元素都是一个指向dictEntry结构的指针，每个dictEntry结构都保存着一个键值对。
```
typedef struct dictEntry{
    void key;
    union{
        void *val;
        uint64_t u64;
        int64_t s64;
    }v;
    struct dictEntry *next;//哈希冲突时，采用链表法解决
}dictEntry;
```
字典
: 
```
typedef struct dict{
    dictType *type;//类型特定函数
    void *privdata;//私有数据
    dictht ht[2];//哈希表
    int trehashidx;//rehash索引，当rehash不进行时，为-1；
}dict;
```
了解：`type`属性是指向dictType结构的指针，每个dictType结构保存了一簇用于操作特定类型键值对的函数，`privdate`保存了传给那些函数的可选参数。

`ht`是一个长度为2的数组，包含了两个dictht哈希表。一般情况下字典只使用`ht[0]`哈希表，`ht[1]`只有在进行rehash的时候使用。`rehashidx`记录了rehash的进度。

哈希算法
: 当要将一个新的键值对添加到字典时，程序需要先根据键值对的键计算出哈希值和索引值，然后根据索引值将节点放到韩系标书组的指定索引上面。Redis使用MurmurHash2算法来计算哈希值(Redis v3.0)。
```
    hash = dict->type->hashFunction(key);
    index = hash & dict->ht[x].sizemask;
```

####解决键冲突：
当有两个或以上数量的键被分配到了哈希表数组的同一个索引上时，我们称这些键发生了冲突。Redis的哈希表使用了**链地址法**解决键冲突，每个哈希表节点都由一个next指针，被分配到同一个索引上的节点可以用next连接成单向链表，新加入的节点总是排在所有节点的前面。

####**扩容（收缩）和rehash**
哈希表的键值对会逐渐的增加或减少，为了让哈希表的负载因子(load factor)，维持在一个合理的范围，程序需要对哈希表进行相应的扩容或收缩。当满足
以下两点任意一点时，扩容开始。当满足负**载因子小于0.1**时，进行收缩。

 1. 服务器目前没有在执行*BGSAVE*命令或者*BGREWRITEAOF*命令，并且哈希表的负载因子大于等于1
 2. 服务器目前正在执行*BGSAVE*命令或者*BGREWRITEAOF*命令，并且哈希表的负载因子大于等于5

其中负载因子计算方法为：

        load_factor = ht[0].used/dictht.size

步骤如下：

 1. 为字典的`ht[1]`分配空间，如果执行的是扩展操作，那么`ht[1]`的大小为大于等于`ht[0].used*2`的最小2^n；若是收缩操作，那么`ht[1]`的大小为大于等于`ht[0].used`的最小2^n。
 2. 将保存在`ht[0]`中的所有键值对rehash（重新计算键的哈希和索引）到`ht[1]`上，并将键值对放置到`ht[1]`。
 3. 当`ht[0]`的所有键值对都迁移到了`ht[1]`上后，释放`ht[0]`，将`ht[1]`设置为`ht[0]`，并在`ht[1]`新建一个空白的哈希表，为下一次rehash做准备。
 
Redis的rehash时**渐进式**的，即不是一次性、集中式完成的，而是分多次完成。这样做是避免键值对过多时，庞大的计算量导致服务器停止服务。渐进式的步骤如下：
 1. 为`ht[1]`分配空间
 2. 在字典中维持`rehashidx`,将其值设置为0，表示rehash正式开始
 3. 在rehash期间，每次对字典的增删查改，程序都会顺带将`ht[0]`哈希表在`rehashidx`索引上的所有键值对rehash到`ht[1]`，当rehash工作完成后，`rehashidx`增加1
 4. 随着字典操作不断执行，最终某个时间上，ht[0]的所有键值对都会被rehash至`ht[1]`,`rehashidx`设为-1，代表rehash完成。
 5. rehash过程中，字典会同时使用两个哈希表，如`ht[0]`没找到，会继续去`ht[1]`找。而添加一律会被保存在`ht[1]`。
 
### 1.4 跳跃表
