## 映射Map
* 定义Map接口
``` java
public interface Map<K,V> {
    void add(K key,V value);//添加Key/Value
    V remove(K key);//删除一对Key/Value
    boolean contains(K key);//是否包含Key
    V get(K key);//使用key查value
    void set(K key,V value);
    int getSize();
    boolean isEmpty();
}
```
* 基于BST修改成Key-Value型
``` java
private class BST<K extends Comparable<K>,V>{
        private class Node{
        public K key;
        public V value;
        public Node left,right;
        public Node(K key, V value){
            this.key = key;
            this.value=value;
            this.left=null;
            this.right=null;
         }
        }
        private Node root;
        private int size;
        public void add(K key, V value) {
            root=add(root, key,value);
        }
        //改进递归算法
        private Node add(Node node, K key,V value){
            if(node==null){
                size++;
                return new Node(key,value);
            }
            if(key.compareTo(node.key)<0){
                node.left=add(node.left,key,value);
            }
            else if(key.compareTo(node.key)>0)
                node.right=add(node.right,key,value);
            else {//key相等，则更新value值
                node.value = value;
            }
            return node;
        }
        public int getSize(){
            return this.size;
        }
        public boolean isEmpty(){
            return this.size==0;
        }

        private Node getNode(Node node, K key){
            if(node==null) return null;
            if(key.compareTo(node.key)==0)
                return node;
            else if(key.compareTo(node.key)>0)
                return getNode(node.right,key);
            else //(key.compareTo(node.key)<0)
                return getNode(node.left,key);
        }
        public boolean contains(K key){
            return getNode(root,key)!=null;
        }
        //获取元素
        public V get(K key){
            Node node = getNode(root,key);
            if(node==null) return null;
            return node.value;
        }
        //更新值
        public void set(K key,V value){
            Node node = getNode(root,key);
            if(node==null)
                throw new IllegalArgumentException("error");
            node.value=value;
        }
        //删除任节点
        public V remove(K key){
            Node node = getNode(root,key);
            if(node==null)
                return null;
            root = removeElement(root,key);
            return root.value;
        }
        private Node removeElement(Node node,K key){
            if(node==null)
                return null;
            if(key.compareTo(node.key)<0){
                node.left=removeElement(node.left,key);
                return node;
            }
            else if(key.compareTo(node.key)>0){
                node.right = removeElement(node.right,key);
                return node;
            }
            else{//要删除的是这个根节点
                //如果待删除的节点的左节点为空
                if(node.left==null){
                    Node rightNode = node.right;
                    node.right=null;
                    size--;
                    return rightNode;
                }
                //待删除节点有节点为空
                else if(node.right==null){
                    Node leftNode = node.left;
                    node.left=null;
                    size--;
                    return leftNode;
                }
                else{//待删除节点左右节点不为空
                    Node successor = minElement(node.right);
                    successor.right=removeMinElement(node.right);
                    size++;//上面删除了节点的右边最小节点
                    successor.left=node.left;
                    node.left=node.right=null;
                    size--;//node节点删除，size--
                    return successor;
                }
            }
        }
        private Node minElement(Node node){
            if(node.left==null)//找到最左的节点
                return node;
            return minElement(node.left);
        }

        private Node removeMinElement(Node node){
            if(node.left==null){
                Node rightNode = node.right;//保存右节点
                node.right=null;
                size--;
                return rightNode;
            }
            node.left = removeMinElement(node.left);
            return node;
        }

    }
```
* 实现基于BST的Map
``` java
//这里将上面修改后支持Key-Value的BST作为内部类
public class BSTMap<K extends Comparable<K>,V> implements Map<K,V> {
   //使用Facede模式进行处理
   private BST<K,V> bst;
     public BSTMap(){
         bst = new BST<K,V>();
     }

    public void add(K key, V value) {
         bst.add(key,value);
    }

    public V remove(K key) {
        return bst.remove(key);
    }
    //判断是否包含
    public boolean contains(K key) {
        return bst.contains(key);
    }
    //通过key查询value
    public V get(K key) {
         return bst.get(key);
    }
    //修改map中某一元素
    public void set(K key, V value) {
         bst.set(key,value);
    }
    //获取元素个数
    public int getSize() {
        return bst.getSize();
    }
    //判断Map是否为空
    public boolean isEmpty() {
        return bst.isEmpty();
    }
}
```
## 集合Set
* 定义一下Set集合的接口
``` java
public interface Set<E> {

    void add(E e);//增加元素
    void remove(E e);//删除元素
    boolean contains(E e);//是否包含元素
    int getSize();//长度
    boolean isEmpty();//是否为空
}
```
* 基于BSTMap实现BSTSet集合
``` java
public class BSTSet<E extends  Comparable<E>> implements Set<E>{
    //这里的value统一用Object替代，类似于Java集合框架处理手段
    private BSTMap<E,Object> bstmap;
    private Object obj;
    public BSTSet(){
        bstmap = new BSTMap<E, Object>();
        obj = new Object();
    }
    //新增元素
    public void add(E e) {
        bstmap.add(e,obj);
    }
    //删除某个元素
    public void remove(E e) {
        bstmap.remove(e);
    }
    //是否包含某个元素
    public boolean contains(E e) {
        return bstmap.contains(e);
    }
    //Set的长度
    public int getSize() {
        return bstmap.getSize();
    }
    //set是否为空
    public boolean isEmpty() {
        return bstmap.isEmpty();
    }
}
```
## 总结
有序集合中的元素具有顺序性，这是基于搜索树实现的。

无序集合中的元素没有顺序性，这是基于哈希表实现的。

这里有个不足，就是没能使用迭代器模式来实现元素的迭代。