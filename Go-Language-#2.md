https://tour.golang.org/flowcontrol/1

##### For
Go 언어는 오직 하나의 반복문을 가진다, for 루프.
for 구문은 세미콜론(;)으로 구분되는 3개의 요소(init, condition expression, post)를 가진다.
```
sum := 0
for i := 0; i < 10; i++ {
    sum += i
}
fmt.Println(sum)
```

다른 언어와 마찬가지로 init와 post는 생략 가능하다.
```
for ; i < 10 ; { 
    ...
}
```

그런데 init와 post가 생략된 경우에는 세미콜론(;)도 생략 가능하다.
```
for i < 10 {
    ...
}
```
마치 C 언어의 while 구문이 됐네?

##### Forever
그런데 저기서 condition expression도 생략 가능하다.
```
for {
    ...
}
```
무한 루프를 아주 심플하게 표현할 수 있겠지?

##### if
소괄호는 필요없지만 중괄호를 필수라는 걸 잊지말자.
```
if x < 0 {
    ...
}
```
그런데 if 구문도 for 구문처럼 init 영역을 가질 수 있다. 
```
if one := 1; one < 2 {
    ...
}
``` 
if의 init 부분에서 선언된 변수는 else 구문에서도 사용할 수 있다.
```
if one := 1; one < 2 {
    fmt.Println(one)
} else {
    fmt.Println(one)
}
``` 

##### Switch
switch 구문은 break 구문이 불필요하다. (보통 다른 언어는 break 구문이 필요하다.)
```
switch number {
case 1: fmt.Println(1)
case 2: fmt.Println(2)
}
```  
case 구문에서 함수도 쓸 수 있다.
```
case f(): 
```

switch 구문에서 조건을 넣지 않을 수도 있다.
이 경우 switch true와 같은 효과를 가진다.
따라서 case 구문의 표현식이 true인 것이 실행될 것이다.
```
switch { // switch true와 동일함
case number < 10:
case number < 11:
case number < 12:
}
```

##### Defer 
defer 구문은 실행을 뒤로 미룬다. 함수가 종료된 이후에 defer로 지정된 구문이 실행된다고 보면 된다.
```
func print() {
    defer fmt.Println("hi")
    fmt.Println("world")
}
```
위 print 함수의 실행 결과는 world hi 이다.

##### Stacking defers
defer 호출은 스택에 쌓이게 되고, 함수 호출이 종료되면 일괄 실행된다.
스택이므로 마지막에 쌓인 것이 가장 먼서 실행된다.
```
func print() {
fmt.Println("counting")
	for i := 0; i < 10; i++ {
		defer fmt.Print(i)
	}
	fmt.Println("done")
}
```  
수행 결과는 done 9876543210 이다.
