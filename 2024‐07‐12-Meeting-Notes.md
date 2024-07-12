Paul and Taylor

Talking with Ukkonen, it's not generally true
that two identical subtrees (connected by a suffix link)
will never deviate from each other and can be replaced with a single subtree / reference.

So this is not as straightforward optimization that we were planning
for database persistence.

Special case where this is true: if two nodes are suffix linked
only share leaves (one-deep) and will only ever have leaves in
the future. (Can one of them ever get new grandchildren added and not the other one?)



<img width="435" alt="image" src="https://github.com/user-attachments/assets/2aa60f8a-b869-4c5c-84e2-87a1f6391700">

<img width="639" alt="image" src="https://github.com/user-attachments/assets/102140c8-3459-4b29-b3b4-8627db896281">


Self-referential definition: not a useful compression idea.

Example that we should only extend / append string fragments
that belong to a "leaf edge".

<img width="441" alt="image" src="https://github.com/user-attachments/assets/78af98e1-7a3e-4814-bf47-63c025e32ac9">

Example Schema

```
model Edge {
  id          Int    @id @default(autoincrement())
  parentId    Int
  childId     Int
  edgeString EdgeStringFragment[]
}

model EdgeStringFragment {
  id          Int    @id @default(autoincrement())
  isLeafEdge  Boolean
  stringFragment String
}
```