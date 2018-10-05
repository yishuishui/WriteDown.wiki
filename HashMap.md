* HashMap的定义及构造函数
``` java
public class HashMap<K,V> implements Map<K,V> {
    private static final int Default_Capacity = 16;
    private static final float Default_load_factor = 0.75f;
    private float load_factor;
    private TreeMap<K,V>[] hashMap; //红黑树数组
    private int size;//当前元素个数
    private int M;//桶的个数
}
```
* HashMap构造函数
``` java
public HashMap(){
        this(Default_Capacity);
    }
    public HashMap(int M){
         this(M,Default_load_factor);
    }
    public HashMap(int M,float load_factor){
        this.M =M;
        this.load_factor=load_factor;
        size = 0;
        hashMap = new TreeMap[M];
        for(int i = 0 ; i < M ; i ++)
            hashMap[i] = new TreeMap<K,V>();
    }
```
* 哈希函数
``` java
 private int hash(K key){
   return (key.hashCode() & 0x7fffffff) % M;
}
```
* 通用方法
``` java
public int getSize() {
        return this.size;
    }

    public boolean isEmpty() {
        return this.size==0;
    }
```
* 增加key-value
``` java
public void add(K key, V value) {
        TreeMap<K, V> map = hashMap[hash(key)];
        if(map.containsKey(key))
            map.put(key, value);
        else{
            map.put(key, value);
            size ++;
            if(size >= load_factor * M)
                resize(2 * M);//扩容
        }
    }
```
* 删除元素
``` java
 public V remove(K key) {
        V ret = null;
        TreeMap<K, V> map = hashMap[hash(key)];
        if(map.containsKey(key)){
            ret = map.remove(key);
            size--;
        }
        return ret;
    }
```
* 修改元素
``` java
public void set(K key, V value) {
        hashMap[hash(key)].put(key,value);
    }
```
* 查询元素
``` java
    public boolean contains(K key) {
        return hashMap[hash(key)].containsKey(key);
    }

    public V get(K key) {
        return hashMap[hash(key)].get(key);
    }
```
* 扩容函数
``` java
 //重新hash散射
    private void resize(int newM){
        TreeMap<K, V>[] newHashMap = new TreeMap[newM];
        for(int i = 0 ; i < newM ; i ++)
            newHashMap[i] = new TreeMap<K,V>();

        int oldM = M;
        this.M = newM;
        for(int i = 0 ; i < oldM ; i ++){
            TreeMap<K, V> map = hashMap[i];
            for(K key: map.keySet())
                newHashMap[hash(key)].put(key, map.get(key));
        }

        this.hashMap = newHashMap;
    }
```