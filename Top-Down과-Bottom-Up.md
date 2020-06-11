## 개요
Top Down과 Bottom Up은 DP 알고리즘을 풀 때 자주 이용되고, 이 외의 다른 알고리즘에서도 자주 비교됨.
### Top Down 개요
Top Down은 큰 문제를 해결하고 작은 문제를 해결하는 방식으로 문제를 해결한다.
### Bottom Up 개요
Bottom Up은 작은 문제를 해결하고 큰 문제를 해결하는 방식으로 문제를 해결한다.

## 예시
Top Down과 Bottom Up 사용 예시는 피보나치 수열을 구현하는 방식으로 예를 들 수 있다.

#### Top Down
```kotlin
fun fibonacci(x : Int) : Int {
    if(x==0) return 1
    if(x==1) return 1
    return fibonacci(x-1) + fibonacci(x-2)
}
```

#### Bottom Up
```kotlin
fun fibonacci(x : Int) : Int {
    val array = IntArray(x) {0}
    for(i in 2 until x) {
        array[i] = array[i-1] + array[i-2]
    }
    return array[x]
}
```
Top Down 방식은 일반적으로 재귀를 이용하며, 위의 예시에서는 시간복잡도가 O(2^n)이 나온다.
Bottom Up 방식은 일반적으로 반복문을 이용하며, 위의 예시에서는 시간복잡도가 O(n)이 나온다.

Top Down 방식은 점화식을 이해하기 쉽지만, 시간복잡도와 메모리 사용량이 많아질 수 있고, 재귀함수를 호출하기 때문에 스택 오버플로우가 발생할 수 있다.

Bottom Up 방식은 Top Down 방식에 비해 시간복잡도와 메모리 사용량을 줄일 수 있다. 이 개념은 이후 메모이제이션(Memoization) 기법으로 이어 설명할 수 있다.