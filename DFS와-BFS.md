## 개요
DFS와 BFS는 그래프 탐색 기법이다.
### DFS 개요
DFS는 Depth First Search의 약자이며, 깊이 우선 탐색이라고도 한다. 루트 노드에서부터 한 방향으로 갈수 있는 곳까지 탐색을 하는 방식이다. 스택을 이용하며, 별도의 자료구조 없이 구현이 가능한 경우도 있다.

#### DFS
```kotlin
val visit : IntArray(size) // size = 노드의 개수
val stack : Stack()

fun DFS(n : Int, adj : Array<LinkedList>) {
    if(visit[n]!=0) return
    adj[n].forEach {
        stack.push(it)
    }
}

//call
DFS(0, adj)
while(stack.size!=0) {
    DFS(stack.pop(), adj)
}
```

### BFS 개요
BFS는 Breadth First Search의 약자이며, 너비 우선 탐색이라고도 한다. 루트 노드에서 인접 노드를 모두 방문하고, 각 노드에서도 인접 노드를 모두 방문하는 방식이다. 큐를 이용하여 구현한다.

#### BFS
```kotlin
val visit : IntArray(size) // size = 노드의 개수
val stack : Queue

fun BFS(n : Int, adj : Array<LinkedList>) {
    if(visit[n]!=0) return
    adj[n].forEach {
        queue.offer(it)
    }
}

//call
BFS(0, adj)
while(queue.size!=0) {
    DFS(stack.pop(), adj)
}
```