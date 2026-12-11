### 1. The [] trap. indexOf uses count and at. Say someone changed it to return index [name];.What would your program do when a user types a name that is not in the network? Be specific about what happens to index .
== If i used index[name] typing a missing name like Dum would add Dum to index_ with the value of 0. The program would then treat Dum as index 0 / the first person instead of printing an error and index_.size() would grow by one. It would not even compile because indexOf is a const and to compile it we would have to remove const. 

### 2. Two shortest paths. Kai and Nia have two different shortest paths in the sample network. Which one does your program print? Explain why, using what you know about addEdge and BFS.
== I get Kai -> Luz -> Milo -> Nia. addEdge puts new neighbors at the front of the chain. Kai's friendship with Jade is added before the one with Luz, so Kai's chain is Luz, then Jade. BFS enqueues Luz first, so Luz reaches Milo first and becomes Milo's parent.

### 3. BFS or DFS. Why does degrees of separation use BFS and not DFS? Describe a network where DFS would print a longer path.
== BFS checks everyone 1 step away, then 2 steps, so it finds the shortest path. DFS just goes as deep as it can. If A, B, and C are all friends, DFS could go A -> B -> C even though A -> C is shorter.

### 4. Big O. With V people and E friendships, what is the Big O of one call to degreesOfSeparation? Your load looks up two names in index for every FRIENDS line. With P people and F friend- ships, what is the Big O of load on average? What would it be if every name landed the same bucket?
== The BFS is O(V + E), though building my path string can be O(V^2) for a very long path. load is O(P + F) on average for the lookups, plus some time checking friend lists for duplicates. If every name was in one bucket, it would be O(P^2 + F * P).

### 5. Double pointers. adj is a Node<int>**. In PA2, choices was a Scene<T>**. What is the same about them, and what is different? Why is adj sized to capacity and not to the number of friendships?
== Both are arrays of pointers made with new[]. choices points to child scenes in a tree, but each adj_ slot points to a list of friends in a graph. adj_ is sized to capacity because each person needs one slot, and the lists grow as friends are added.

### 6. Your network. Describe your network in two or three sentences. Run all three questions on it. What did the program tell you that you did not expect?
== My network uses PlayStation characters. It has 15 characters and 15 friendships in two groups: a chain of 6 from Sully to Ellie, and a group of 9 built around Kratos, Atreus, Aloy and Jin. Sully and Ellie are 5 degrees apart, Kratos is suggested Jin (2 mutual), Mimir (2 mutual) and Selene (1 mutual), and there are 2 friend groups.
The thing I didn't expect was I though kratos would have more friends but jin does as he has 4 friends.