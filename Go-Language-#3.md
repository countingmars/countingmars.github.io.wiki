https://tour.golang.org/moretypes/1

##### Pointers
Go는 포인터 타입을 제공한다.
포인터는 메모리 주소를 가진 변수이다.
T 타입에 대한 포인터 타입은 *T이다. 포인터 타입의 zero value는 nil이다.
`var p *int`

& 연산자로 변수에 대한 포인터 값(메모리 주소)을 알아낼 수 있다.
```
i := 42
p := &i
```

포인터 변수를 통해 실제 변수 접근하고자 한다면 * 연산자를 사용해야.
```
i := 42
p := &i
*p = 21
```
이를 dereferencing(역참조?) 혹은 indirecting(우회접근?)이라고 한다.
C언어와 달리 Go는 포인터 연산을 지원하지 않는다.

... writing ...