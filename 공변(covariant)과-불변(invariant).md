* 공변(covariant)
    * Type Args 앞에 +를 추가해서 표기
        * `[+A]`
 
    * 가변 지정자(variance annotation : 가변주해)
    * 위의 예제와 같은 args를 양(positive)의 매개변수 라고 함 
    * explain
        * 만일 Dog가 Animal의 subtype이면 List[Dog]가 List[Animal]의 subtype으로 간주된다
        * generally
            * X가 Y의 subtype일 때, 모든 type X와 Y에 대해 List[X]는 List[Y]의 하위형식이다

* 불변(invariant)
    * 공변(covariant)과 달리 Type Args앞에 +가 없으면 불변(invariant)
        *`[A]`

* covariant에 대해
 자바와 비교할 수는 없으나 이해를 하기 위해 비교 아닌 비교를 하자면 아래와 같다.
 > Java 에서 `List<Dog>`가 `List<Animal>`의 서브타입이 될 수는 없다

 > 그러나 Scala의 covariant는 서브타입이 될 수 있다.

수정할 부분이 있으면 수정해주세요 
정확하지 않을 수 있습니다.