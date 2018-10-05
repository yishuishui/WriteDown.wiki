
>    哈希是一种散射表，它是一种key-value型存储结构。
>    最常规的实现就是使用一个数组，将不同的key取模映射到同一个桶中，然后这个桶中使用单向链表来存储不同的key-value值。
>    在哈希表中，我们需要根据元素的哈希值来计算对应的桶，在Java集合框架中，默认的桶长度为11，加载因子为0.75。
>    我们这里也采用默认的桶长度为11.

* hashTable节点实现

  首先来实现一下每个桶下面的链表Entry结构
``` java
 private class Entry<K,V>{
        private class Node{
            public K key;
            public V value;
            public Node next;

            public Node(K key,V value, Node next){
                this.key = key;
                this.value = value;
                this.next = next;
            }

            public Node(K key,V value){
                this(key,value, null);
            }

            public Node(){
                this(null,null, null);
            }

            @Override
            public String toString(){
                return key.toString()+","+value.toString();
            }
        }

        private Node head;//链表头结点
        private int size;//链表元素个数，也可以通过方法计算，这里用变量统计

        public Entry(){//构造函数
            head = null;
            size = 0;
        }

        public int getSize(){// 获取链表中的元素个数
            return size;
        }

        public boolean isEmpty(){// 返回链表是否为空
            return size == 0;
        }

        public void add(K key,V value){//添加键值对
            if(head ==null)
                head = new Node(key,value);
            else{
                Node prev = head;

                for(int i = 0 ; i < size - 1 ; i ++)
                {
                    if(prev.key.equals(key))//如果存在这个key，就替换value
                    {
                        prev.value = value;
                        return;
                    }
                    prev = prev.next;
                }
                if(prev.key.equals(key))
                {
                    prev.value=value;
                    return;
                }
                prev.next = new Node(key,value, prev.next);
            }
                size ++;
        }

        public V get(K key){//根据key找值，找不到返回null
            if(key ==null)
                throw new NullPointerException("key is null");
            Node cur = head;
            for(int i = 0 ; i < size ; i ++)
            {
                if(cur.key.equals(key))
                    return cur.value;
                cur = cur.next;
            }
            return null;
        }
		
        public boolean contains(K key){// 查找是否存在key
            if(head ==null)
                return false;
            Node cur = head;
            while(cur != null){
                if(cur.key.equals(key))
                    return true;
                cur = cur.next;
            }
            return false;
        }


        public void removeElement(K key){ //根据key删除元素
            if(head==null)
                return;
            Node prev = head;
            while(prev.next != null){
                if(prev.next.key.equals(key))
                    break;
                prev = prev.next;
            }
            if(prev.next != null){
                Node delNode = prev.next;
                prev.next = delNode.next;
                delNode.next = null;
                size --;
            }
        }

    }
```
* Hashtable定义

下面来实现一下HashTable。
在Java集合框架中的Hashtable是一种线程安全的，在每个函数前加上了Sychronize关键字，我们这里不按照这样，即不考虑线程安全。
``` java
public class HashTable<K,V> {
    Entry<K,V> hashtable[];
    private int M;
    private int size;

    public HashTable(int M){
        this.M = M;
        size = 0;
        hashtable = new Entry[M];
        for(int i=0;i<M;i++)
            hashtable[i] = new Entry();
    }
    public HashTable(){
        this(11);
    }
}
```
* 哈希函数设计

 这个地方的哈希函数设置和Java集合框架中一样，主要用于根据hashcode来将元素分散到不同的桶中。
``` java
private int hash(K key){
        return (key.hashCode()& 0x7fffffff)%M;
    }
```

* 添加元素

这里需要注意，假如元素的key已经存在，就替换value值。
``` java
public void add(K key, V value){ 
        Entry entry = hashtable[hash(key)];
        if(entry.contains(key))
            entry.add(key, value);
        else{
            entry.add(key, value);
            size ++;
        }
    }
```

* 删除元素
``` java
 public void remove(K key){//根据key删除
        Entry entry =hashtable[hash(key)];
        if(entry.contains(key))//如果包含，就删除
        {
            entry.removeElement(key);
            size--;
        }
    }
```

* 是否包含key
``` java
public boolean contains(K key) {//是否包含key
        Entry entry = hashtable[hash(key)];
        return entry.contains(key);
    }
```

* 根据key获取value
 ``` java
 public V get(K key){//通过key查value
        return hashtable[hash(key)].get(key);
    }
 ```
* 总结

 1. HashTable的基本原理就是采用M个数组做桶，桶中每一个元素就是一个单链表。
 2. 当元素的hashcode被散射到各个桶中，散射的过程就是取余。
 3. 一般情况下，取余采用素数，这样有利于将hashcode均匀打散，这是有数学依据的。

 此外，可以参考java集合框架中那样，设置加载因子，当达到一定程度就扩容。这个设计原理也叫“lazy策略”，在很多框架中都有这种设计思想。这里不写扩容，因为也没有写重哈希过程。不过这个不难。可以参考前面的文章数组的实现，那里包括了扩容和缩容。