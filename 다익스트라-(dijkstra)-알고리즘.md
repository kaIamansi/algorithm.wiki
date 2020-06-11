## 개요
하나의 정점에서 모든 정점까지의 최단 경로를 구하는 알고리즘이다.

## 전제조건
모든 간선의 비용이 양수여야 한다.

## 로직
우선 우선순위 큐(priorityQueue), 비용을 담은 배열(dist)
1. 처음에는 시작점을 제외한 모든 노드에 비용을 Infinity로 설정한다. (더 큰 값이 나올 가능성이 없는 값으로 초기화.)
2. priorityQueue에 시작점을 push한다.
3. priorityQueue에서 pop한 뒤, 해당 노드의 비용이 dist[i]보다 높지 않다면 인접한 노드로 이동한다.
만약, 0번 정점에서 1번 정점으로 이동했다면, min(dist[0] + cost[0][1], dist[1])을 연산한 후, dist[1]에 저장하고, priorityQueue에 1번 노드와 비용을 넣는다.
4. priorityQueue에서 꺼낸 정점의 비용이 Infinity라면, 로직을 종료한다.

## [Reference](https://hsp1116.tistory.com/42)