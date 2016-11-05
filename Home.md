# LinkedList
* DummyNode
可以避免 if null 的判斷，簡化代碼
* 雙指針／快慢指針

[Linked List的复习总结](http://www.jianshu.com/p/3d4be8cbf94b)

# Tree
## 树的遍历
> Binary Tree遍历问题有一个关键点就是当指针走到底层以后如何返回的问题

| traversal/method    | recursive | iterative                   | Morris                          |
|---------------------|-----------|-----------------------------|---------------------------------|
| preorder            |           | 需要stack, 另外可以利用更新root本身来实现遍历O(lgN)的额外空间 | 不需要额外空间                  |
| inorder             |           |                             | 實作與preordr一樣，輸出順序不同 |
| postorder(較為複雜) |           |                             | 實作很不一樣                    |

### level order traversal
用 iterative 的方式，不過使用queue来代替stack的作用：