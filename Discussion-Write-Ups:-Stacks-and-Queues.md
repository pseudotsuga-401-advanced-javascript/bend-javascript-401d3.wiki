# Stacks and Queues

## Stacks

A stack is a data structure composed of nodes wherein every node contains a reference to the next node in the stack. Similar to a singly-linked list no node contains a reference to the previous node. 

### Stack Jargon 

1. Node - An individual value on the stack, along with a reference to the next node in the stack. 
2. Top - The 'top' of the stack, or the last node placed into the stack's structure. 
3. Peek - A method to view the top node in the stack, this method is generally used to avoid NullReference errors in the case of an empty stack. 
4. Push - When a node is placed onto the top of the stack it is said to be "pushed". 
5. Pop - The inverse of pushing a node, "popping" a node is the action of removing it from the top of the stack. 
6. FILO/LIFO - First In Last Out/Last In First Out - These terms describe the behavior of a stack. The first node pushed into the stack will always be the last out, and the last node pushed into the stack will always be the first popped. These are **unavoidable** traits of the stack data structure.

### Further Description of Stack Methods

#### Push

Order of Operations: 
1. Assign the next property of the new node to reference the current top property of the stack. 
2. Reassign the top property of the stack to reference the new node. 

```` 
Pseudocode: 
ALGORITHM push(Node)
// INPUT <-- Node to be added
// OUTPUT <-- undefined

Node.next <-- Stack.top
Stack.top <-- Node
````

> Time Complexity of a Stack Push Method is O(1): No matter how large the stack the addition process is for one node. 

#### Pop

Order of Operations: 
1. Declare a temporary reference that points to the current top node. 
2. Reassign the top property of the stack to reference the next property of the top node. 
3. Assign the next property of the temporary reference to be null. This enables garbage collection. 
4. Return the node to which the temporary reference points .

````
Pseudocode:
ALGORITHM pop()
// INPUT <-- None
// OUTPUT <-- Top Node on Stack

temp <-- Stack.top
top <-- top.next
temp.next <-- null

RETURN temp
````

> Time complexity of a Stack Pop Method is O(1): Stack size is irrelevant as only the top node is acted upon. 

#### Peek

Order of Operations: 
1. return top node of stack

````
Pseudocode:
ALGORITHM peek()
//INPUT <-- none
//OUTPUT <-- Stack.top

return top
````

> Time complexity also O(1), for the same reason as above.

## Queues

A queue is another data structure composed of nodes with interlinked references. It differs from a stack in that it is programatically accessible from both sides with **front** and **rear** properties. 

Another significant difference is the order of action: Queues return values first in/first out and last in/last out -- 
the inverse of stacks.

 