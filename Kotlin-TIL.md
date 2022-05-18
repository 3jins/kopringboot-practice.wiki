주의: 책이나 강의를 통해 공부한 내용이 아니며, 내가 다른 언어에서 동일하게 경험해 본 문법은 설명이 누락되어 있기 때문에 이 문서의 내용과 순서에는 근본이 없음.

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
>
> First initializer block: Uno
>
> Second property: Dos
>
> Second initializer block: Dos
### secondary constructors
- primary constructor가 없는 경우
```kotlin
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

## Companion Object
### No `static` in Kotlin
- `static` 상수나 함수가 필요한 경우 클래스 바깥(패키지 내)에 선언하여 사용. 다음 두 코드는 동일하게 동작.
```java
// java
package com.sejin.test;

public class Test {
  public static final String MY_CONSTANT = "메롱";

  public static String test() {
    return "메롱";
  }
}
```
```kotlin
// kotlin
package com.sejin.test

const val MY_CONSTANT = "메롱"

test(): String {
  return "메롱"
}
```
### 자바와 동일한 방식으로 사용하기: Companion Object
- 다음의 상황에서 사용
  - 특정 클래스와 밀접한 연관이 있는 경우
```kotlin
package com.sejin.test

class Test {
  companion object {
    const val MY_CONSTANT = "메롱"
    
    test(): String {
      return "메롱"
    }
  }
}
```

## const vs val
### const
- 컴파일타임에 결정되어 고정
- 생성자의 파라미터로 받는 것도 불가능
- 자바의 `static final` 포지션
### val
- 런타임에 결정되어 고정
- 자바의 `final` 포지션