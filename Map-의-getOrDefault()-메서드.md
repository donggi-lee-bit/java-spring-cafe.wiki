# getOrDefault

찾는 키가 존재한다면 찾는 키의 값을 반환, 없다면 기본 값은 반환하는 메서드

## getOrDefault(Object key, V DefaultValue)

- key : 값을 가져와야 하는 요소의 key
- defaultValue : 지정된 키에 매핑된 값이 없는 경우 반환될 기본 값
- 반환 값 : 찾는 key가 존재하면 해당 key에 매핑되어 있는 값 반환, 그렇지 않으면 default 값 반환.