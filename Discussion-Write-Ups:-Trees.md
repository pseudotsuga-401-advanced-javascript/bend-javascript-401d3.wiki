# Trees

## Common terminology of Trees
- Node -- An individual item or value existing on the tree.
- Root -- The top or first node on the tree. 
- Left Child -- The node that is positioned to the left of the tree's root. 
- Right Child -- The node that is positioned to the right of the tree's root. 
- Edge -- A branch or link between two nodes
- Leaf -- A node without any children.
- Height -- The number of edges from the root to the absolute bottom leaf. 

## Traversing a Tree
The most common to traverse through a tree is using recursion. With these types of traversals we often use the call stack to remember our path back when we reach an endpoint. 

### Depth First
In this type of traversal the first priority is to reach the bottom layer of the tree first. 
1. Pre-order: root >> left >> right
2. In-order: left >> root >> right
3. Post-order: left >> right >> root

## Breadth First
This type of travesal moves through the tree one level at a time. Breadth-First Traversals typically use a queue to move through the tree.

## Binary Trees
Trees can have as many edges per node as you want, but in a binary tree those edges are restricted to two. Binary trees are not inherently sorted. 

## Binary Search Trees 
Binary Search Trees do have some sort of structure attached to them. All nodes smaller than the root appear to the left of the root and all larger values fall to the right. 
Searching a binary tree is very fast because each node's value can be compared against the target value and then the decision is only made to left or right and a large range of values don't have to be checked. 