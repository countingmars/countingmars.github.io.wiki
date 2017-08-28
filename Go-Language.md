### A Tour of Go

##### Package
Go 프로그램은 main 패키지가 엔트리이다.
패키지 선언은 이렇게 한다.
```package main```

또한 main 패키지의 main() 함수에서 시작된다.
```
func main() {
	...
}
```

##### Import
다른 패키지를 사용하는 방법은 이런 식이다.
```
import "math"
```

이런 방식도 있다.
```
import ( 
	"fmt"
	"math"
	"math/rand"
)
```
**factored import** 라고 불리며, 권장되는 방식이다.


임포트한 패키지의 기능을 사용하고 싶다면 이런 식이다.
```
fmt.Println(math.Pi)
math.Sqrt(7)
rand.Intn(10)
```

##### Exported names
위의 코드를 잘보면 패키지의 함수가 모두 대문자로 시작한다는 것을 확인할 수 있다.
그렇다. **외부에 노출할 요소는 항상 대문자로 시작**해야 한다.

##### Functions
함수의 파라미터는 아래처럼 선언할 수 있다.
```
func add(x int, y int) int { 
	return x + y 
}
```
변수명이 먼저오고 그 뒤에 타입이 있다는 점에 유의하자.


함수 파라미터의 타입은 생략 될 수 있다.
마지막 하나만 쓰면 된다.
```
func add(x, y int) int {
	return x + y
}
```

##### Multiple results
함수는 여러개의 값을 반환할 수 있다.
교환(swap) 함수를 예로 들어보자.
```
func swap(x, y string) (string, string) {
	return y, x
}
function main() {
	a, b := swap("a", "b")
	frm.Println(a, b)
}
```

##### Named return values
반환값에 이름을 줄 수 있다.
```
func swap(x, y int) (a, b int) {
	a = y
	b = x
	return
}
```
반환값을 명시하지 않는 return 구문은 **naked return** (벌거벗은 반환)이라고 부르며, 실제로는 named return values 를 반환한다. 여기서는 a와 b를 반환한다.

만약 너무 긴 함수에서 naked return을 쓰면 가독성을 해치게 된다. 
위의 swap 함수는 이렇게 사용한다.
```
fmt.Println(swap(1, 2)) // 결과는 2 1
```

##### Variables
변수 여러개를 선언할 때 var를 쓸 수 있다. 타입은 맨 마지막에 쓴다.
```
var c, python, java bool
var i int
```

##### Variables with initializers
변수는 선언 즉시 초기화될 수 있다.
```
var a, b int = 1, 2
```
초기화될 때 타입을 예측할 수 있으므로, 타입 표기를 생략할 수도 있다.
```
var a, b,c = 1, 2, "hi"
```

##### Short variable declarations
함수 내부에서만 쓸 수 있는 짧은 변수 선언법도 있다.
```
a := 1
```

함수 외부에서는 모든 문장이 var, func와 같은 키워드로 시작해야 한다. 
따라서 := 를 함수 외부에서는 사용할 수 없다.


  
