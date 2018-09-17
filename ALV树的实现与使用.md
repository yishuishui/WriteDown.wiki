* 引言

    由于二分搜索树在极端情况下可能退化成一个链表，因此AVL树可以改善树的平衡性。
   
    这里先说明AVL树是一颗平衡二叉树，它满足两个条件：
    （1）任意节点的左右节点高度差不超过1;
    （2）它还是一个二分搜索树;
* AVL平衡树节点定义
``` java
private class Node{
     private K key;
     private V value;
     private Node left,right;
     public int height;//新增了节点高度统计
     public Node(K key,V value){
        this.key=key;
        this.value=value;
        this.left=null;
        this.right=null;
        height=0;
     }
}
```
* AVLTree构造函数
``` java
public class AVLTree<K extends Comparable<K>,V> {
    private Node root;
    private int size;
    public AVLTree(){
        root=null;
        size=0;
    }
}
```
* 辅助方法
``` java
    //AVL树的元素个数
    public int getSize(){
        return this.size;
    }
    //AVL树是否为空
    public boolean isEmpty(){
        return this.size==0;
    }
    //返回AVL树的节点高度
    private int getHeight(Node node){
        if(node==null)
            return 0;
        return node.height;
    }
```
* 计算平衡因子
``` java
//获得节点的平衡因子,也就是左右节点的高度差
private int getBalanceFactor(Node node){
    if(node==null)
        return 0;
    return getHeight(node.left)-getHeight(node.right);
}
```
* 判断是否是平衡二叉树
``` java
public boolean isBalanced(){
    return isBalanced(root);
}
private boolean isBalanced(Node node){
    if(node==null)
        return true;
    int balanceFactor =getBalanceFactor(node);
    if(Math.abs(balanceFactor)>1)
        return false;
    return isBalanced(node.left)&&isBalanced(node.right);
}
```
* LL的右旋转与RR的左旋转
``` java
       /*
        *            y
        *           / \
        *          T4  x                     x
        *             / \                   / \
        *            T3  z    ---->        y   z
        *               / \               / \ / \
        *              T1 T2             T4 T3T1 T2
        */
    private Node LeftRotate(Node y){//左旋转
        Node x = y.right;
        Node T3 =x.left;
        x.left = y;
        y.right=T3;
        y.height = Math.max(getHeight(y.left),getHeight(y.right))+1;
        x.height=Math.max(getHeight(x.left),getHeight(x.right))+1;
        return x;
    }

       /*
        *            y
        *           / \
        *          x  T4                 x
        *         / \                   / \
        *        z  T3    ---->        z   y
        *       / \                   / \ / \
        *      T1 T2                 T1 T2T3 T4
        */
    private Node RightRotate(Node y){//右旋转
        Node x = y.left;
        Node T3 = x.right;
        x.right = y;
        y.left=T3;
        y.height = Math.max(getHeight(y.left),getHeight(y.right))+1;
        x.height = Math.max(getHeight(x.left),getHeight(x.right))+1;
        return x;
    }
```
* LR和RL
``` java
        //下面介绍LR操作
        /*
        *            y                 y
        *           / \               / \
        *          x  T4             z  T4
        *         / \               / \
        *        T1  z    ---->    x  T3
        *           / \           / \
        *          T2 T3         T1 T2
        */
       //同样的，RL和上面类似;
```
* 添加节点
``` java
    //添加一个元素
    public void add(K key,V value){
        root=add(root, key,value);
    }

    //改进递归算法
    private Node add(Node node,K key,V value){
        if(node==null){
            size++;
            return new Node(key,value);
        }
        if(key.compareTo(node.key)<0){
            node.left=add(node.left,key,value);
        }
        else if(key.compareTo(node.key)>0)
            node.right=add(node.right,key,value);
        else
            node.value=value;
        //更新height值
        node.height = 1+Math.max(getHeight(node.left),getHeight(node.right));
        //计算平衡因子
        int BalanceFactor =getBalanceFactor(node);
        //维护平衡性
        if(BalanceFactor<-1&&getBalanceFactor(node.right)<=0)//RR
            return LeftRotate(node);
        if(BalanceFactor>1&&getBalanceFactor(node.left)>=0)//LL
            return RightRotate(node);
        if(BalanceFactor>1&&getBalanceFactor(node.left)<0)//LR
        {
            node.left = LeftRotate(node.left);
            return RightRotate(node);
        }
        if(BalanceFactor<-1&&getBalanceFactor(node.right)>0) {//RL
            node.right = RightRotate(node.right);
            return LeftRotate(node);
        }
        return node;
    }
```
* 删除一个节点
``` java
public void removeElement(K key){
        removeElement(root,key);
    }

    private Node removeElement(Node node,K key){
        if(node==null)
            return null;
        Node retNode;
        if(key.compareTo(node.key)<0){
            node.left=removeElement(node.left,key);
            retNode =node;
        }
        else if(key.compareTo(node.key)>0){
            node.right = removeElement(node.right,key);
            retNode = node;
        }
        else{//要删除的是这个根节点
            //如果待删除的节点的左节点为空
            if(node.left==null){
                Node rightNode = node.right;
                node.right=null;
                size--;
                return rightNode;
            }
            //待删除节点右节点为空
            else if(node.right==null){
                Node leftNode = node.left;
                node.left=null;
                size--;
                return leftNode;
            }
            else{//待删除节点左右节点不为空
                Node successor = minElement(node.right);
                successor.right=removeElement(node.right,successor.key);
                size++;//上面删除了节点的右边最小节点
                successor.left=node.left;
                node.left=node.right=null;
                size--;//node节点删除，size--
                return successor;
            }
            //更新height值
            retNode.height = 1+Math.max(getHeight(retNode.left),getHeight(retNode.right));
            //计算平衡因子
            int BalanceFactor =getBalanceFactor(retNode);
            //维护平衡
            if(BalanceFactor<-1&&getBalanceFactor(retNode.right)<=0)//RR
                return LeftRotate(retNode);
            if(BalanceFactor>1&&getBalanceFactor(retNode.left)>=0)//LL
                return RightRotate(retNode);
            if(BalanceFactor>1&&getBalanceFactor(retNode.left)<0)//LR
            {
                retNode.left = LeftRotate(retNode.left);
                return RightRotate(retNode);
            }
            if(BalanceFactor<-1&&getBalanceFactor(retNode.right)>0) {//RL
                retNode.right = RightRotate(retNode.right);
                return LeftRotate(retNode);
            }
        }
    }
```
* 总结
  AVL树是一种平衡的二分搜索树，能够有效克服BST在极端情况下退化成链表。
  它能有效保持树的平衡性。其中最重要的就是在添加元素的时候执行RR/LL/LR/RL操作维护二叉树的平衡。
