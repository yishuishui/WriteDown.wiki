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
//添加一个元素
public void add(E e){
   root = add(root,e);
}
//改进递归算法,添加元素
private Node add(Node node,E e){
   if(node==null){
       size++;
       return new Node(e);
   }
   if(e.compareTo(node.e)<0){
       node.left=add2(node.left,e);
   }
   else if(e.compareTo(node.e)>0)
       node.right=add2(node.right,e);
   else {}
     return node;
}
```
* 查询节点是否存在
``` java
public boolean contains(E e){
   return contains(root,e);
}
private boolean contains(Node node,E e){
   if(node==null) 
       return false;
   if(e.compareTo(node.e)==0) 
       return true;
   else if(e.compareTo(node.e)<0)
       return contains(node.left,e);
   else
       return contains(node.right,e);
}
```
* 二叉树的遍历
``` java
//二叉树前序遍历，递归版本
public void preOrder(){
    preOrder(root);
}
private void preOrder(Node root){
    if(root==null)
       return;
    System.out.println(root.e);
    preOrder(root.left);
    preOrder(root.right);
}
//前序遍历，非递归版本
private void preOrder2(Node root){
    Stack<Node> stack = new ArrayStack<Node>();
    stack.push(root);
    while(!stack.isEmpty()){
        Node cur = stack.pop();
        System.out.println(cur.e);
        if(cur.right!=null) stack.push(cur.right);
        if(cur.left!=null) stack.push(cur.left);
   }
}
//二叉树的中序遍历,递归版本
public void inOrder(){
   inOrder(root);
}
private void inOrder(Node root){
   if(root==null)
       return;
    inOrder(root.left);
    System.out.println(root.e);
    inOrder(root.right);
}
//后续递归，递归版本
public void postOrder(){
    postOrder(root);
}
private void postOrder(Node root){
   if(root==null)
       return;
   postOrder(root.left);
   postOrder(root.right);
   System.out.println(root.e);
}
```
* 广度优先遍历，层次遍历
``` java
//层次遍历
public void levelOrder(){
     levelOrder(root);
}
private void levelOrder(Node root){
     Queue<Node> queue =  new ArrayQueue<Node>();
     queue.enqueue(root);//压人队列
     while(!queue.isEmpty()){
        Node cur = queue.dequeue();//出队列
        System.out.println(cur.e);
        if(cur.left!=null) queue.enqueue(cur.left);
        if(cur.right!=null) queue.enqueue(cur.right);
    }
}
```
* 获取BST的最大/小值
``` java
//获取BST的最大值、最小值
public E minElement(){
    if(size==0)
        throw new IllegalArgumentException("error");
    return minElement(root).e;
}
private Node minElement(Node node){
   if(node.left==null)//找到最左的节点
       return node;
   return minElement(node.left);
}
public E maxElement(){
    if(size==0)
       throw new IllegalArgumentException("error");
     return maxElement(root).e;
}
private Node maxElement(Node node){
   if(node.right==null)//找到最左的节点
       return node;
   return maxElement(node.right);
}
```
* 删除BST的最大值、最小值
``` java
//删除最小值
public E removeMinElement(){
    E ret = minElement();
    root=removeMinElement(root);
    return ret;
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
//删除最大值
public E removeMaxElement(){
    E ret = maxElement();
    root=removeMaxElement(root);
    return ret;
}
private Node removeMaxElement(Node node){
    if(node.right==null){
       Node leftNode = node.left;//保存右节点
       node.left=null;
       size--;
       return leftNode;
     }
    node.right = removeMaxElement(node.right);
    return node;
}
```
* 删除任意节点
``` java
public void removeElement(E e){
     removeElement(root,e);
}

private Node removeElement(Node node,E e){
     if(node==null)
         return null;
     if(e.compareTo(node.e)<0){
         node.left=removeElement(node.left,e);
         return node;
     }
     else if(e.compareTo(node.e)>0){
         node.right = removeElement(node.right,e);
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
            //找后驱节点作为跟节点
            Node nextRoot= minElement(node.right);
            nextRoot.right=removeMinElement(node.right);
            size++;//上面删除了节点的右边最小节点
            nextRoot.left=node.left;
            node.left=node.right=null;
            size--;//node节点删除，size--
            return nextRoot;
         }
   }
}
```
## 二分搜索树的应用
* Leetcode 上面的二叉树的前序、中序、后序、层次遍历。
* 删除二叉树的内存回收，使用后续遍历。
* rank操作（给一个元素，求出第几名)、select操作(给你一个第几名，求值）。