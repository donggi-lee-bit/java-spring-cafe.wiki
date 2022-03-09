# compute()

V compute(K key,BiFunction<? super K, ? super V, ? extends V> remappingFunction)
- key의 값에 대해 어떻게 연산할지 정의한다. 기존의 key에 대한 값이 없는 경우 V는 null로 생성된다.

```java
Map<String, Integer> map = new HashMap<>();
map.put("a", 1);
System.out.println(map.compute("a", (s, integer) -> integer + 1));    // result : 2
System.out.println(map);    // {a = 2}
```