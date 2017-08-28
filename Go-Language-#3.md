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

##### Structs
구조체(stuct)는 필드(구조체가 가지는 변수)의 묶음이다.
```
type Vertex struct {
    X int
    Y int
}
func main() {
    fmt.Println(Vertex{1, 2})
}
```
. 연산자로 구조체의 필드에 접근가능하다.
```
v := Vertex{1, 2}
v.X = 3
fmt.Println(v.X)
```

##### pointers to structs
포인터 뒤에 숨어있는 변수에 접근하기 위해서는 (*p) 형식으로 써야한다. 따라서 구조체의 필드에 접근하는 방식은 이런 식인데 `(*p).X` 너무 번거롭기 때문에 p.X로 바로 쓸 수 있게 편의를 봐줬다.
```
p := &Vertex{1, 2}
fmt.Println(p.X)
``` 

##### Struct Literals
구조체를 생성할 때 마치 json 처럼 접근할 수 있다.
```
v1 := Vertex{ X: 1, Y: 2 }
v2 := Vertex{ X: 1 } // Y는 int에 대한 zero value가 할당되므로 0이 된다.
V3 := Vertex{} // X, Y 둘다 0이 된다. 
```

##### Arrays
int 배열을 만들고 싶으면 이런 식이다. 
```
var a = [10]int
```
타입 T에 대한 배열은 [n]T라는 의미이다.  
또한 배열의 사이즈는 배열의 일부이므로 변경될 수 없다. 하지만 Go는 유용한 기능을 많이 제공해준다고 하니 기대해보자. 
```
var names = [2]string { "john", "mars" }
```

##### Slices
Array는 고정된 사이즈를 가지지만, Slice는 동적으로 사이즈되는 배열에 대한 유연한 뷰(view)라고 한다.
```
var s []int
```
배열을 선언할 때는 [n]type이지만, 슬라이스를 선언할 때는 []type이다.
```
primes := [6]int{2, 3, 5, 7, 11, 13}
var s []int = primes[1:4] 
``` 
위 코드는 primes 배열의 1번째 요소부터 4번째 요소까지(총 3개) 조회하여 s라는 슬라이스를 생성하고 있다.

##### Slices are like references to arrays
슬라이스는 배열에 대한 참조일 뿐이다. 따라서 슬라이스의 요소에 접근하여 값을 수정하면, 사실은 뒤에 숨어있는 배열의 값을 수정하게 되는 것이다. 

##### Slice literals
리터럴에 대한 슬라이스도 가능하다.
```
s := []int{ 1, 2 }
```

##### Slice defaults
슬라이스를 만들 때, 인덱스 지정을 생략할 수도 있다.   
슬라이스의 첫번째 인자의 디폴트는 0이고, 두번째 인자의 디폴트는 그 배열의 length이다. 
```
array := [5]int { 1, 2, 3, 4, 5 }
slice := array[:5]
slice := array[0:]
slice := array[:]
slice := array[0:5]
```  
위의 표현은 모두 동일한 의미이다.

##### Slice length and capacity
슬라이스의 length는 슬라이스의 아이템 갯수이다.
슬라이스의 capacity는 슬라이스 뒤에 숨어있는 배열의 아이템 갯수이다.
슬라이스의 length는 len(s)으로 알 수 있고, capacity는 cap(s)으로 알 수 있다.

... ing ...