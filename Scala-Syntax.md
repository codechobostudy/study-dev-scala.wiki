# Scala's Syntax 

- `*`
 - 메서드 파라미터에 가변인자를 적용하기 위해 사용
 - 자바의 `...`와 유사
 - ` 0 ~ n` 개의 인자라고 생각하면 될 듯 
 - 메서드 내부에서 가변인자가 Seq 로 바인딩 됨
 - def head(args: Int*): Int = args.head // 내부에서 Seq 로 바인딩 되어 Seq의 메서드인 head를 사용
 - head(1,2,3) // => 1
- `_*` 
 - Seq를 가변인자 메서드에 적용할 때 사용
 - String.format("%s + %s = %s", "1","2","3")
 - String.format("%s + %s = %s", Seq("1","2","3"):_*) // 1 + 2 = 3
- `-`
 - import에서는 `import *`과 같은 의미 
 - 다음과 같은 lambda에서
    - `x => x + 1` 을 `_ + 1`로 하면
    - 여기에서 `_`는 `x => x`와 같은 의미
 - `switch`에서는 `default:`와 같음
    - `_ :` 로 표현