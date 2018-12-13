二叉搜索树（Binary Search Tree）是指一棵空树或者具有下列性质的二叉树：

* 若任意节点的左子树不空，则左子树上所有节点的值均小于它的根节点的值；
* 若任意节点的右子树不空，则右子树上所有节点的值均大于它的根节点的值；
* 任意节点的左、右子树也分别为二叉查找树；
* 没有键值相等的节点。

[维基百科 - 二叉搜索树](https://zh.wikipedia.org/wiki/%E4%BA%8C%E5%85%83%E6%90%9C%E5%B0%8B%E6%A8%B9)

### 前序遍历(preorder tree walk)

定义：在访问BST节点时，访问顺序递归地满足 root→left→right 的顺序。

### 中序遍历(inorder tree walk)

定义：在访问BST节点时，访问顺序递归地满足 left→root→right left→root→right 的顺序。

### 后序遍历(postorder tree walk)

定义：在访问BST节点时，访问顺序递归地满足left→right→root的顺序。


## 算法题：

[897. Increasing Order Search Tree](https://leetcode.com/problems/increasing-order-search-tree/)