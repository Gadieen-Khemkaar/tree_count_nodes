# ✅ Count Nodes in a Binary Tree

## 📋 Problem Statement

Given the root of a binary tree, count the total number of nodes in the tree.

---

## ⚡ Solution Approach

We use a **simple recursive solution** based on the following principle:

* The total number of nodes in a tree is:
   `1 (for the current node) + nodes in the left subtree + nodes in the right subtree`

### Steps:

1. If the current node is `nullptr`, return 0 (base case).
2. Otherwise, return:

   ```cpp
   1 + countNodes(root->left) + countNodes(root->right);
   ```

This way, we traverse every node exactly once.

---

## ✅ Code Example

```cpp
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode() : val(0), left(nullptr), right(nullptr) {}
 *     TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
 *     TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
 * };
 */
class Solution {
public:
    int countNodes(TreeNode* root) {
        if (!root) {
            return 0;
        }
        return 1 + countNodes(root->left) + countNodes(root->right);
    }
};
```

---

## 📊 Time & Space Complexity

* ✅ Time Complexity: O(n), where n is the number of nodes in the tree (we visit each node exactly once).
* ✅ Space Complexity: O(h), where h is the height of the tree (due to recursion stack).

---

## ✅ Example

### Input Tree:

```
       1
     /   \
    2     3
   / \
  4   5
```

### Output:

```
5 (Total nodes)
```

---

## 📝 Notes

* Handles edge case when the tree is empty.
* Simple and elegant solution using recursion.
* Ideal for beginner practice on binary tree problems.

