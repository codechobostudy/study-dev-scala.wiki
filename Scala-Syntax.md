# Scala's Syntax 

- `_*` 
 - 자바의 `...`와 유사
 - ` 0 ~ n` 개의 인자라고 생각하면 될 듯 
- `-`
 - import에서는 `import *`과 같은 의미 
 - 다음과 같은 lambda에서
    - `x => x + 1` 을 `_ + 1`로 하면
    - 여기에서 `_`는 `x => x`와 같은 의미
 - `switch`에서는 `default:`와 
    - `_ :`