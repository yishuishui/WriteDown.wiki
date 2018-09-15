## 二分搜索树
* ### 二分搜索树的实现
* 二叉树节点定义
``` java
//由于要将节点定义作为内部类
 private class Node{
        public E e;
        public Node left, right;

        public Node(E e){
            this.e = e;
            left = null;
            right = null;
        }
    }
```
* 二分搜索树的构造函数
``` java
 public class BST<E extends Comparable<E>>{
    private Node root;
    private int size;

    public BST(){
        root = null;
        size = 0;
    }
}
```
* 二分搜索树的基本方法
``` java
//BST树的元素个数
public int getSize(){
    return this.size;
}
//BST树是否为空
public boolean isEmpty(){
    return this.size==0;
}
```
* 添加节点
``` java

```
* 查询节点
``` java
```
* ### 二分搜索树的应用
* Leetcode 