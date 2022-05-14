주의: 책이나 강의를 통해 공부한 내용이 아니며, 내가 다른 언어에서 동일하게 경험해 본 문법은 설명이 누락되어 있기 때문에 이 문서의 내용과 순서에는 근본이 없음.

[toc]

## Constructor
### primary constructor
- 딱 하나만 존재.
- 클래스 선언부에 들어감.
```kotlin
class Cat constructor (private val color: Color) { ... }
```
- 생성자에 접근제한자가 없는 경우 `constructor` 키워드 생략 가능.
```kotlin
class Cat (private val color: Color) { ... }
```
- 로직은 기본적으로 들어가지 않음. 생성자 로직이 필요한 경우 `init` 블록에 넣을 수 있음. `init` 블록은 쪼개서 써도 됨. 실행 순서는 아래 예시와 같음.
```kotlin
class InitializationOrderTest(
  private val param1: String,
  private val param2: String,
) {
    val firstProperty = "First property: $param1".also(::println)
 
    init {
        println("First initializer block: {param1}")
    }
 
    val secondProperty = "Second property: $param2".also(::println)
 
    init {
        println("Second initializer block: {param1}")
    }
}
 
fun main(args: Array<String>) {
    InitializationOrderTest("Uno", "Dos")
}
```
> First property: Uno
> First initializer block: Uno
> Second property: Dos
> Second initializer block: Dos
### secondary constructors
- primary constructor가 없는 경우
```kotiln
class Node {
  private var children: MutableList<Node> = mutableListOf<Node>()

  constructor(private val parent: Node) {
    this.children.add(parent)
  }
}
```
- primary constructor가 있는 경우: `this` 생성자를 이용하여 primary constructor를 호출해야 함.
```kotlin
class Cat(private val color: Color) {
  private var catKind: CatKind

  constructor(private val catKind: CatKind) : this(color) {
    this.catKind = catKind
  }
}
```
### default constructor
- 아무 생성자도 명시적으로 작성하지 않은 경우, 파라미터를 받지 않는 primary constructor가 생성됨.