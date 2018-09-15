## 集合Set
* 定义一下Set集合的接口
``` java
public interface Set<E> {

    void add(E e);//增加元素
    void renmove(E e);//删除元素
    boolean contains(E e);//是否包含元素
    int getSize();//长度
    boolean isEmpty();//是否为空
}
```
* 基于BST tree实现Set
``` java
public class BSTSet<E extends  Comparable<E>> implements Set<E>{
    private BST<E> bst;
    
    public BSTSet(){
        bst = new BST<E>();
    }

    public void add(E e) {
        bst.add(e);
    }

    public void renmove(E e) {
        bst.removeElement(e);
    }

    public boolean contains(E e) {
        return bst.contains(e);
    }

    public int getSize() {
        return bst.getSize();
    }

    public boolean isEmpty() {
        return bst.isEmpty();
    }
}
```
* 基于数组、链表实现Set集合
## 映射Map