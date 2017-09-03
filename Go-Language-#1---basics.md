https://tour.golang.org/basics/1

##### Package
Go 프로그램은 main 패키지가 실행의 시작지점이다.  
패키지 선언은 이렇게 한다.

```
package main
```

또한 main() 함수부터 실행된다.
```
package main
func main() {
    // entry point of this program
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
swap 함수를 예로 들어보자.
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
변수는 선언 즉시 초기화(값 할당)될 수 있다.
```
var a, b int = 1, 2
```
초기화될 때 타입을 예측할 수 있으므로, 타입 표기를 생략할 수도 있다.
```
var a, b, c = 1, 2, "hi"
```

##### Short variable declarations
함수 내부에서만 쓸 수 있는 짧은 변수 선언법도 있다.
```
a := 1
```

함수 외부에서는 모든 문장이 var, func와 같은 키워드로 시작해야 한다. 
따라서 := 를 함수 외부에서는 사용할 수 없다.

##### Zero values
초기화 하지않는 변수는 zero value를 가지게 된다.
각 타입별 zero value는 다음과 같다.
- 숫자형 : 0 
- 불린형 : false
- 문자형 : ""
  
##### Type conversions
타입 변환은 명시적으로 이루어져야 한다.
```
var i int = 42
var f float64 = float64(i)
var u uint = uint(f)
```
요약하면 T(v) 함수가 v 값을 T타입으로 변환하는 함수이다. 
말이 어렵지?

##### Type inference
타입을 명시하지 않고 변수를 선언했을 때, 그 변수의 타입은 할당하는 값에 의해 추론된다.
```
var a int
i := a // i는 int 타입이 적용된다. 
f := 3.14 // float64 타입
c := 0.867 + 0.5i // complex128 타입

fmt.Printf("%T %T %T", i, f, c)
```

##### Constants
상수를 정의하고자 한다면 const 키워드를 써야한다.
const 키워드와 :=를 함께 쓰지는 못한다.

```
package main
import "fmt"
const PI = 3.14

func main() {
    const one = 1
    const text = "string"
    const truth = true
    fmt.Println(PI, one, text, truth)
}
```

