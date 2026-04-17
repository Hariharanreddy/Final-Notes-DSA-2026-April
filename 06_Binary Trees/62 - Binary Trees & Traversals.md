<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Complete Notes: Binary Trees \& Traversals

## Introduction to Trees

A **tree** is a non-linear data structure where nodes can be connected with multiple nodes. This is different from linear data structures like linked lists where one node connects to only one other node.

Trees can be visualized like family trees - starting from a grandfather (root), going to father and uncle (children), and continuing down through generations.

![alt text](image-1.png)

## Basic Terminology

### Node

Each element of a tree that stores data. A node is the fundamental building block of a tree structure.

### Root

The top node from which the tree starts. Every tree has exactly one root node.

### Parent and Child

- **Child**: Nodes that are directly below and connected to another node
- **Parent**: The node directly above connected nodes

For example, if node 3 has children 9 and 4, then 3 is the parent and 9 and 4 are its children.

### Siblings

Nodes that share the same parent. For example, if both 9 and 4 have parent 3, then 9 and 4 are siblings.

### Ancestor and Descendant

- **Ancestor**: All nodes linked above a particular node
- **Descendant**: All nodes linked below a particular node


### Leaf Node

Nodes that have no children. These are the terminal nodes of the tree.

### Binary Tree

A tree where every node has at most 2 children (0, 1, or 2 children).

Based on the transcript, I'll create comprehensive notes for this Binary Trees lecture with code examples and diagrams. Here are the detailed notes:

***

## Binary Tree

A binary tree is a tree where **every node has ≤ 2 children** (0, 1, or 2 children).

### Node Structure

```cpp
class Node {
public:
    int data;
    Node* left;
    Node* right;
    
    // Constructor
    Node(int d) {
        this->data = d;
        this->left = NULL;
        this->right = NULL;
    }
};
```

**Diagram:**
```
    [Data | Left* | Right*]
         Node Structure
```

***

IMP Core Rule

. (dot) → when you have an object

-> (arrow) → when you have a pointer to an object

Using an object
Node n;
n.data = 10;   // dot operator

Using a pointer
Node* p = &n;
p->data = 10;  // arrow operator

## Creating a Binary Tree (Recursion)

### Build Tree Function

```cpp
Node* buildTree(Node* root) {
    cout << "Enter the data: " << endl;
    int data;
    cin >> data;
    
    // Base case: -1 means NULL
    if(data == -1) {
        return NULL;
    }

    root = new Node(data);
    
    // Build left subtree
    cout << "Enter data for inserting in left of " << data << endl;
    root->left = buildTree(root->left);
    
    // Build right subtree
    cout << "Enter data for inserting in right of " << data << endl;
    root->right = buildTree(root->right);
    
    return root;
}
```

### Example Tree Creation

**Input sequence:** `1 3 7 -1 -1 11 -1 -1 5 17 -1 -1 -1`

**Resulting Tree:**
```
         1
        / \
       3   5
      / \   \
     7  11  17
```

**How recursion works:**
1. Start at root (1)
2. Go left → create node 3
3. Go left of 3 → create node 7
4. Go left of 7 → -1 (NULL), return
5. Go right of 7 → -1 (NULL), return
6. Go right of 3 → create node 11
7. Continue pattern...

***

## Tree Traversals

### 1. Level Order Traversal (BFS)

Prints nodes level by level from top to bottom.


WISDOM -> Whenever the node is popped from queue, its children nodes are pushed into the queue. 

```cpp
void levelOrderTraversal(Node* root) {
    queue<Node*> q;
    q.push(root);
    q.push(NULL);  // Separator for levels
    
    while(!q.empty()) {
        Node* temp = q.front();
        q.pop();
        
        if(temp == NULL) {
            cout << endl;  // Level completed
            if(!q.empty()) {
                q.push(NULL);  // Add separator for next level
            }
        }
        else {
            cout << temp->data << " ";
            
            if(temp->left) {
                q.push(temp->left);
            }
            
            if(temp->right) {
                q.push(temp->right);
            }
        }
    }
}
```

**Example Tree:**
```
         1
        / \
       3   5
      / \   \
     7  11  17
```

**Output:**
```
1
3 5
7 11 17
```

**Key Concept:** Use a queue and NULL as a level separator.

***

### 2. Inorder Traversal (LNR)

**Order:** Left → Node → Right

```cpp
void inorder(Node* root) {
    // Base case
    if(root == NULL) {
        return;
    }
    
    inorder(root->left);      // L - Go left
    cout << root->data << " "; // N - Print node
    inorder(root->right);     // R - Go right
}
```

**Example Tree:**
```
         1
        / \
       3   5
      / \   \
     7  11  17
```

**Traversal Flow:**
1. Start at 1 → Go left
2. At 3 → Go left
3. At 7 → Go left (NULL) → **Print 7** → Go right (NULL)
4. Return to 3 → **Print 3** → Go right
5. At 11 → Go left (NULL) → **Print 11** → Go right (NULL)
6. Return to 1 → **Print 1** → Go right
7. At 5 → Go left
8. At 17 → Go left (NULL) → **Print 17** → Go right (NULL)
9. Return to 5 → **Print 5** → Go right (NULL)

**Output:** `7 3 11 1 17 5`

***

### 3. Preorder Traversal (NLR)

**Order:** Node → Left → Right

```cpp
void preorder(Node* root) {
    // Base case
    if(root == NULL) {
        return;
    }
    
    cout << root->data << " "; // N - Print node
    preorder(root->left);      // L - Go left
    preorder(root->right);     // R - Go right
}
```

**Example Tree:**
```
         1
        / \
       3   5
      / \   \
     7  11  17
```

**Traversal Flow:**
1. **Print 1** → Go left
2. **Print 3** → Go left
3. **Print 7** → Go left (NULL) → Go right (NULL)
4. Return to 3 → Go right
5. **Print 11** → Go left (NULL) → Go right (NULL)
6. Return to 1 → Go right
7. **Print 5** → Go left
8. **Print 17** → Go left (NULL) → Go right (NULL)
9. Return to 5 → Go right (NULL)

**Output:** `1 3 7 11 5 17`

***

### 4. Postorder Traversal (LRN)

**Order:** Left → Right → Node

```cpp
void postorder(Node* root) {
    // Base case
    if(root == NULL) {
        return;
    }
    
    postorder(root->left);     // L - Go left
    postorder(root->right);    // R - Go right
    cout << root->data << " "; // N - Print node
}
```

**Example Tree:**
```
         1
        / \
       3   5
      / \   \
     7  11  17
```

**Traversal Flow:**
1. Start at 1 → Go left
2. At 3 → Go left
3. At 7 → Go left (NULL) → Go right (NULL) → **Print 7**
4. Return to 3 → Go right
5. At 11 → Go left (NULL) → Go right (NULL) → **Print 11**
6. Return to 3 → **Print 3**
7. Return to 1 → Go right
8. At 5 → Go left
9. At 17 → Go left (NULL) → Go right (NULL) → **Print 17**
10. Return to 5 → Go right (NULL) → **Print 5**
11. Return to 1 → **Print 1**

**Output:** `7 11 3 17 5 1`

***

## Traversal Mnemonics

| Traversal | Code | Meaning |
|-----------|------|---------|
| **Inorder** | LNR | Go **L**eft → Print **N**ode → Go **R**ight |
| **Preorder** | NLR | Print **N**ode → Go **L**eft → Go **R**ight |
| **Postorder** | LRN | Go **L**eft → Go **R**ight → Print **N**ode |



***

## Practice Example: Complex Tree

**Tree Structure:**
```
           2
          / \
         3   4
        / \
       6   5
```

### Inorder (LNR): `6 3 5 2 4`

**Step-by-step:**
- Start at 2 (L) → Go to 3
- At 3 (L) → Go to 6
- At 6 (L) → NULL, (N) → Print 6, (R) → NULL
- Back to 3 (N) → Print 3
- At 3 (R) → Go to 5
- At 5 (L) → NULL, (N) → Print 5, (R) → NULL
- Back to 2 (N) → Print 2
- At 2 (R) → Go to 4
- At 4 (L) → NULL, (N) → Print 4, (R) → NULL



***

## Building Tree from Level Order


```cpp
Node* buildFromLevelOrder(Node* root) {
    queue<Node*> q;
    
    cout << "Enter data for root: " << endl;
    int data;
    cin >> data;
    root = new Node(data);
    q.push(root);
    
    while(!q.empty()) {
        Node* temp = q.front();
        q.pop();
        
        cout << "Enter left node for: " << temp->data << endl;
        int leftData;
        cin >> leftData;
        
        if(leftData != -1) {
            temp->left = new Node(leftData);
            q.push(temp->left);
        }
        
        cout << "Enter right node for: " << temp->data << endl;
        int rightData;
        cin >> rightData;
        
        if(rightData != -1) {
            temp->right = new Node(rightData);
            q.push(temp->right);
        }
    }
    
    return root;
}
```

**Key Difference:** No recursion used; uses queue to process nodes level by level.

***

## Complete Working Code

```cpp
#include <iostream>
#include <queue>
using namespace std;

class Node {
public:
    int data;
    Node* left;
    Node* right;
    
    Node(int d) {
        this->data = d;
        this->left = NULL;
        this->right = NULL;
    }
};

// Build tree using recursion
Node* buildTree(Node* root) {
    cout << "Enter the data: " << endl;
    int data;
    cin >> data;
    
    
    if(data == -1) {
        return NULL;
    }

    root = new Node(data);
    
    cout << "Enter data for inserting in left of " << data << endl;
    root->left = buildTree(root->left);
    
    cout << "Enter data for inserting in right of " << data << endl;
    root->right = buildTree(root->right);
    
    return root;
}

// Level order traversal
void levelOrderTraversal(Node* root) {
    queue<Node*> q;
    q.push(root);
    q.push(NULL);
    
    while(!q.empty()) {
        Node* temp = q.front();
        q.pop();
        
        if(temp == NULL) {
            cout << endl;
            if(!q.empty()) {
                q.push(NULL);
            }
        }
        else {
            cout << temp->data << " ";
            if(temp->left) q.push(temp->left);
            if(temp->right) q.push(temp->right);
        }
    }
}

// Inorder traversal (LNR)
void inorder(Node* root) {
    if(root == NULL) return;
    
    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

// Preorder traversal (NLR)
void preorder(Node* root) {
    if(root == NULL) return;
    
    cout << root->data << " ";
    preorder(root->left);
    preorder(root->right);
}

// Postorder traversal (LRN)
void postorder(Node* root) {
    if(root == NULL) return;
    
    postorder(root->left);
    postorder(root->right);
    cout << root->data << " ";
}

int main() {
    Node* root = NULL;
    
    // Build tree
    root = buildTree(root);
    
    // Traversals
    cout << "Level Order Traversal:" << endl;
    levelOrderTraversal(root);
    
    cout << "\nInorder Traversal: ";
    inorder(root);
    
    cout << "\nPreorder Traversal: ";
    preorder(root);
    
    cout << "\nPostorder Traversal: ";
    postorder(root);
    
    return 0;
}
```

***

## Key Points to Remember

1. **Tree vs Linked List:** Trees are non-linear; linked lists are linear
2. **Binary Tree Rule:** Each node has ≤ 2 children
3. **Node Structure:** Data + Left pointer + Right pointer
4. **Level Order:** Uses queue + NULL separator for levels
5. **Traversal Codes:** LNR (Inorder), NLR (Preorder), LRN (Postorder)
6. **Recursion Flow:** Solve for one node; recursion handles the rest

***

When a tree node must support **multiple children (not just left/right)**, the structure changes from a **binary tree** to a **general / N-ary tree**.

---

## 1. Most Common: **N-ary Tree using `vector` of children**

This is the **industry + interview standard**.

```cpp
struct Node {
    int data;
    vector<Node*> children;

    Node(int d) {
        data = d;
    }
};
```

### Why this is preferred

* Any number of children (0…N)
* Dynamic and flexible
* Clean recursion
* Used in **LeetCode N-ary tree problems**

### Conceptual View

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20200330230743/Untitled-Diagram6415.jpg)

![Image](https://i.sstatic.net/Uc3QZ.jpg)

![Image](https://media.geeksforgeeks.org/wp-content/uploads/n-ary-tree.png)

---

## 2. Fixed Number of Children (e.g., 3-ary, 4-ary tree)

Use this **only if the number of children is fixed and known**.

```cpp
struct Node {
    int data;
    Node* child1;
    Node* child2;
    Node* child3;

    Node(int d) : data(d), child1(NULL), child2(NULL), child3(NULL) {}
};
```

### When to use

* Game trees
* Decision trees with fixed branches
* Rare in interviews unless explicitly stated

## 5. Simple Recursive Build (N-ary Tree Example)

```cpp
Node* buildTree() {
    int data;
    cin >> data;

    if (data == -1) return NULL;

    Node* root = new Node(data);

    int childCount;
    cin >> childCount;

    for (int i = 0; i < childCount; i++) {
        root->children.push_back(buildTree());
    }

    return root;
}
```

---

## One-Line Interview Answer (Very Important)

> If a tree node can have multiple children, we use an **N-ary tree structure**, typically implemented with a `vector<Node*> children` inside the node.


## Homework Assignments

1. Implement **Reverse Level Order Traversal** (bottom to top)
2. Implement all three traversals (Inorder, Preorder, Postorder) **iteratively** without recursion
3. Practice counting leaf nodes in a binary tree


(https://www.youtube.com/watch?v=5NiXlPrLslg)