# Trie树
字典树是一种高效的字符串查询结构，其优点在于时间复杂度只和字符串长度相关。
其缺点是空间浪费严重。相当于拿空间换时间的一种策略。
*  [208. Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/description/)
* 字典树的节点定义
``` java
     private class Node{
        private boolean isWord;
        public TreeMap<Character,Node> next;
        public Node(boolean isWord){
            this.isWord = isWord;
            next = new TreeMap<Character,Node>();    
        }
        public Node(){
            this(false);
        }
    }
```
* 字典树的构造函数
``` java
class Trie {
    private Node root;
     
    public Trie() {
        root = new Node();
    }
```  
* 插入字符串
``` java
    public void insert(String word) {
        Node cur = root;
        for(int i=0;i<word.length();i++){
            char c = word.charAt(i);
            if(cur.next.get(c)==null){
                cur.next.put(c,new Node());
            }
            cur = cur.next.get(c);
        }
        //if(!cur.isWord){
          cur.isWord = true;
    }
``` 
* 查询是否存在某一单词
``` java   
    public boolean search(String word) {
        Node cur =root;
        for(int i=0;i<word.length();i++){
            char c = word.charAt(i);
            if(cur.next.get(c)==null){
                return false;
            }
            cur = cur.next.get(c);
        }
        return cur.isWord;
    }
``` 
* 判断是否是某一个前缀单词
``` java  
    public boolean startsWith(String prefix) {
        Node cur = root;
        for(int i = 0;i<prefix.length();i++){
            char c = prefix.charAt(i);
            if(cur.next.get(c)==null)
                return false;
            cur = cur.next.get(c);
        }
        return true;
    }
}
``` 