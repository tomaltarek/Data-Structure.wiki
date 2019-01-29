# Related Theory: 

## Linked list

A linked list is made of nodes, the last item of the node is a pointer to the next node. This list stays at heap, therefore linked list can be increased as wish. Unlike array , linked lists are not contiguous which means nodes can be hovered anywhere in RAM. Therefore linked list is efficient and good way of using memory. 
In C, a struct is created to represent a node, the struct is kind of recursivd in that the item which is most developers name as next is the pointer of the same struct. 
A global variable (most people name it as head) needs be created to hold the first element of the list, although at the very first it should be assigned null. When the first node is created in the heap, head should hold the address of that node and should not be changed throughout the program. head is the only reference point of the list. 
To find location where to add/delete a node, usually a while loop is used. To add a node we al least need two variables, one to create a new node, and other is for dealing with the head.

## Tree

Tree is non linear and recursive (Reducing something in same similar manner) data structure. 
Some data are hiarachial in nature like a company hieararchy or a family tree or a folder structure. 
Tree starts with a root node. Nodes may or many not have children node. The nodes that dont have child nodes are called leaf. Nodes of same parents are siblings.Similarly another term is grandparent. 

Tree property: 
If total number of nodes is n, then number of link is (n-1). 
Depth of any node is no of links from the root node. 
Height of node is longest path to a leaf. 

Use case: 
Manage hierarchial data 
Quick search/insertion/deletion 
Dictionary 
Network routing 

Binary Search Tree
For searching , inserting, and reoving nodes from a binary - linked list is efficient way. The tree must be in dicipline meaning left node must always have a lesser value than right node. 
