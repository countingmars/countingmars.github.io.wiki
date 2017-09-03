### Methods
Go는 클래스가 없지만, 타입(type 키워드로 정의된 것)에 method를 추가할 수는 있다.  
method는 receiver를 가지는 함수이다.  

receiver는 func 키워드와 함수명 사이에 나온다.  
```
func (v Vertex) add() { fmt.Println(v.Lat, v.Long) }
```
위 예제에서 Vertex 타입의 메서드를 정의했다.  
func와 add() 사이의 (v Vertex) 가 receiver이다.  

마치 클래스의 method 호출하듯이 사용할 수 있다.
```
v := Vertex{}
v.add()
```

다만 메서드는 같은 패키지에 정의된 타입에 대해서만 생성할 수 있다. 다른 패키지의 타입에 메서드를 추가할 수는 없다.

### Pointer receivers
포인터 receiver를 사용함으로써 오브젝트를 공유할 수 있다. 만약 value receiver를 쓴다면 원본 오브젝트의 복제본이 method에 전달된다. 따라서 오브젝트가 공유되지 못한다. 만약 method를 호출해서 receiver의 값이 변경되기를 원한다면 pointer receiver를 사용하자.
```
type Adder struct {
    Sum int
}
func (a *Adder) add(v int) {
    a.Sum += v
}
func (a Adder) addToCopy(v int) {
    a.Sum += v
}
func main() {
    adder := Adder{}
    adder.add(1)
    adder.addToCopy(1)
}
```
### Methods and pointer indirection
method 혹은 function에 파라미터를 pointer로 사용한다면 호출 하는 곳에서도 타입을 맞춰줘야 한다. 하지만 method의 경우 편의를 위해 receiver의 타입이 value receiver인 경우에는, 편의를 위해 pointer receiver와 value receiver 둘 다를 허용해준다.

```
func (v Vertex) add() { ... }
func main() {
    v := Vertex{}
    p := &v
    v.add() // it's ok
    p.add() // it's also ok, interpreted as (*p).add()
}
```
