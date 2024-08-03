# Suffix Tree Using Ukkonen's Algorithm


### What is Suffix Tree?

A suffix tree is a tree data structure usually used to store a list of strings. It is also known as the compressed version of a trie. Unlike a trie, each unique suffix in the list is compressed together and represented by a single node or branch in a suffix tree. It is a strong data structure used in different string processing applications, specifically in bioinformatics; for tasks such as searching for patterns in DNA sequences. 


**The key features are:**
- The concatenation of the edge labels on the path from the root to a leaf (i) exactly spells out the suffix of (S) starting at position (i).
- No two edges starting from a node can have edge labels beginning with the same character.

### Example

For the string (S = "abcabxabcde"), the suffix tree would contain all suffixes of (S):
*  "abcabxabcde"
*  "bcabxabcde"
*  "cabxabcde"
*  "abxabcde"
*  "bxabcde"
*  "xabcde"
*  "abcde"
*  "bcde"
*  "cde"
*  "de"
*  “e”


### Applications of Substring

**1. Search for substring:** Check if a substring exists within the main string.
**2. Pattern Matching:** locate all occurrences of a pattern within a string.
**3. Genomic Analysis:** Analyze  DNA sequence for common patterns.


![image](https://github.com/user-attachments/assets/8dd98688-5dd8-4250-83f0-9cb0491aa733)

_Suffix tree built for 2 DNA sequences_



**_Suffix tree configuration_** 

Suffix trees can be created using algorithms such as Ukkonen's method, which builds the tree in linear time in relation to the string length.

_**Ukkonen's Algorithm: What Is It?**_

A suffix tree can be efficiently constructed in O(n) time using Ukkonen's algorithm. One character at a time, it adds to the suffix tree slowly, adjusting the tree structure as it goes.


### Key features of Ukkonen's Algorithm
**Active point:** This consists of active_node, active_length and active_edge. They are used to keep track of the current position in the tree.
**Remainder:** The number of suffixes yet to be added to the tree.
**Suffix Links:** Pointers/links used to jump from one node to another.













# Constructing Suffix Tree for `abcabxabcde` Using Ukkonen's Algorithm

Key Elements in the Images:

**Active Node:** 
The active node is the current node from which the algorithm is trying to extend the tree. It is the node where the active point resides.


**Active Edge:** 
The active edge is the edge labeled with the character from the string that the active point is currently traversing. 

**Active Length:** 
The active length is the number of characters matched along the active edge. It indicates how far along the active edge the algorithm is. 

**Remainder:** 
The remainder is the number of suffixes yet to be added to the tree. It keeps track of how many suffixes are left to be processed in the current phase. 


## Steps and Operations:

**1. Initial Setup:**
* String: `abcabxabcde`
* The suffix tree is initially empty.
* No active length, node or remainder

![InitiaL](https://github.com/user-attachments/assets/29f85a0f-7a89-4e44-bc46-7d0fb6a90053)





2. **Step-by-Step Addition:**

   **Iteration 1:** Add 'a':
* The tree after adding 'a':
* The Suffix tree has no active node, active length, active edge or remainder
![Iteration 1](https://github.com/user-attachments/assets/722e4683-087f-4078-b76f-bb8d5a3d884c)





   **Iteration 2:** Add 'b':
* The tree after adding 'b':
* The Suffix tree has no active node, active length, active edge or remainder
  
![Iteration2](https://github.com/user-attachments/assets/78972e49-5894-40f9-8464-5ec2a11ef14f)



  **Iteration 3:** Add 'c':
* The tree after adding 'c':
* The Suffix tree has no active node, active length, active edge or remainder
![Iteration3](https://github.com/user-attachments/assets/9efdf55e-ae76-4237-ac25-0906688c4f47)





 **Iteration 4:** Add 'a':
* The tree after adding 'a':
* The suffix tree has 0 active node, 1 active length, active edge: a i.e traversing from point ‘a’
* The remainder is 1, meaning there are still 1 suffix to be added to the tree.

![Iteration4](https://github.com/user-attachments/assets/bfb6ba6b-8a83-436f-9c93-cd14af721899)




 **Iteration 5:** Add 'b':
* The tree after adding 'b':
* The suffix tree has 0 active node, 2 active length, active edge: a i.e traversing from point ‘a’
* The remainder is 2, meaning there are still 2 suffixes to be added to the tree.
![Iteration5](https://github.com/user-attachments/assets/6a80582b-7042-476e-bba1-86c34eb99b07)



_Note_:
**Adding New Character:**
* When a new character is added, the algorithm checks if it can extend the current path or needs to create a new branch.
* The suffix tree grows by extending existing edges or adding new edges based on the characters in the string and the current active point.


**Iteration 6:** 1st remaining Suffix;

_Current Suffix Tree:_
- Nodes: 0, 1, 2, 3, 4, 5
- Edges:
  - 0 -> 2 (bcabx)
  - 0 -> 3 (cabx)
  - 0 -> 4 (ab)
  - 4 -> 1 (cabx)
  - 4 -> 5 (x)

**Explanation**:
- The algorithm is currently at the root node (0), on the edge labeled 'b', one character into the edge.
- There is one suffix left to add.
- The suffix tree at this point includes the suffixes: "bcabx", "cabx", "ab", "cabx", "x".

![Iteration6](https://github.com/user-attachments/assets/159b4505-2ed1-44da-9022-559f9368c230)



**Iteration 7:** 2nd remaining Suffix;

_Current Suffix Tree:_
- Nodes: 0, 1, 2, 3, 4, 5, 6, 7
- Edges:
  - 0 -> 2 (bcabx)
  - 0 -> 3 (cabx)
  - 0 -> 4 (ab)
  - 4 -> 1 (cabx)
  - 4 -> 5 (x)
  - 6 -> 2 (x) 
  - 6 -> 7 (x)

**Explanation**:
- The algorithm has completed processing all suffixes for the current character 'b'. 
- The active point is reset to the root node (0) with no active edge or length. 
- The remainder is 0, indicating all suffixes for the current character have been added to the tree.
![Iteration7](https://github.com/user-attachments/assets/7880c99b-1f9d-4a9b-a7cb-2a383a0ff9c9)





 **Iteration 8:** Add 'x':
* The tree after adding 'x':
* The Suffix tree has no active node, active length, active edge or remainder

![Iteration8](https://github.com/user-attachments/assets/248cf110-a6ab-4f66-8810-c93906142246)

 



**Iteration 9:** Add 'a':
* The tree after adding 'a':
* The suffix tree has 0 active node, 1 active length, active edge: a i.e traversing from point ‘a’
* The remainder is 1, meaning there are still 1 suffix to be added to the tree.



 
![Iteration9](https://github.com/user-attachments/assets/31e61280-d1d1-4157-b48a-133f92fcaa91)






**Iteration 10:** Add 'b':
* The tree after adding 'b':
* The suffix tree has 4 active nodes, 0 active length, 0 active edge
* The remainder is 2, meaning there are still 2 suffixes to be added to the tree.
![10](https://github.com/user-attachments/assets/03db35fd-884d-4bb6-a72b-cd829b1aca15)






**Iteration 11:** Add 'c':
* The tree after adding 'c':
* The suffix tree has 4 active nodes, 1 active length, active edge: ‘c’ i.e traversing from point ‘c’
* The remainder is 3, meaning there are still 3 suffixes to be added to the tree.
![11](https://github.com/user-attachments/assets/02bc8fbb-7e8a-4134-a758-5740904a87e8)






**Iteration 12:** 1st remaining Suffix:

_Current Suffix Tree:_
- Nodes: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
- Edges:
  - 0 -> 3 (cabxabcd)
  - 0 -> 8 (xbcd)
  - 0 -> 4 (ab)
  - 0 -> 6 (b)
  - 4 -> 9 (c)
  - 4 -> 5 (xabcd)
  - 6 -> 2 (clabxabcd)
  - 6 -> 7 (xabcd)
  - 9 -> 1 (abxabcd)
  - 9 -> 10 (d)

**Explanation**:
- The algorithm has matched 1 character 'c' on the active edge.
- The active point is at node 6, edge 'c', with an active length of 1.
- The remainder is 2, indicating there are 2 suffixes left to process for the current character.


![12](https://github.com/user-attachments/assets/4ba33639-81e6-4d42-bc36-beb387d72ca0)





**Iteration 13:** 2nd remaining Suffix:

_Current Suffix Tree:_
- Nodes: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12
- Edges:
  - 0 -> 3 (cabxabcd)
  - 0 -> 8 (xbcd)
  - 0 -> 4 (ab)
  - 0 -> 6 (b)
  - 4 -> 9 (c)
  - 4 -> 5 (xabcd)
  - 6 -> 2 (clabxabcd)
  - 6 -> 7 (xabcd)
  - 9 -> 1 (abxabcd)
  - 9 -> 10 (d)
  - 0 -> 11 (c)
  - 11 -> 12 (d)

**Explanation:**
- The algorithm has matched 1 character ('c') on the active edge.
- The active point is at node 0, edge 'c', with an active length of 1.
- The remainder is 1, indicating there is 1 more suffix left to process for the current character.

![13](https://github.com/user-attachments/assets/f1235873-d85b-4b93-b3fe-15c1c5b1f7dd)





**Iteration 14:** 3rd remaining Suffix:

_Current Suffix Tree:_
- Nodes: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14
- Edges:
  - 0 -> 3 (cabxabcd)
  - 0 -> 8 (xbcd)
  - 0 -> 4 (ab)
  - 0 -> 6 (b)
  - 0 -> 13 (c)
  - 13 -> 14 (d)
  - 4 -> 9 (c)
  - 4 -> 5 (xabcd)
  - 6 -> 2 (clabxabcd)
  - 6 -> 7 (xabcd)
  - 9 -> 1 (abxabcd)
  - 9 -> 10 (d)
  - 11 -> 12 (d)

**Explanation**:
- The current phase has completed, with all suffixes for the new character processed.
- The active point is at the root node, with no active edge or length.
- The remainder is 0, indicating readiness for the next phase.
![ite14](https://github.com/user-attachments/assets/fa62d639-de2e-4bb3-8323-4846a5973fbf)






  **Iteration 15:** Add 'c':
* The tree after adding 'd':
* The Suffix tree has no active node, active length, active edge or remainder
![15](https://github.com/user-attachments/assets/1b24f6f0-b88c-4392-9bde-d24b3f2c128c)




  
 **Final Iteration:** Add 'e':
* The tree after adding 'e':
* The Suffix tree has no active node, active length, active edge or remainder

![16](https://github.com/user-attachments/assets/9e34d28e-2a83-441b-99c7-66e16c1020aa)



_Note_:
The ‘$’ symbol represents the end of the string. It is a unique termination character for the original string ensuring all the suffix and distinct and they each terminate at a “leaf node”. Basically, it marks the end of a string.
![17](https://github.com/user-attachments/assets/9dd9a761-6036-4f25-810c-de42cd12eb17)

