###### 참조링크
* [공홈](http://doc.rust-lang.org/1.0.0-beta.4/book/ownership.html)
* [borrow와 lifetime 분석글](http://arthurtw.github.io/2014/11/30/rust-borrow-lifetimes.html)

***

#### 1. mutable borrow와 immutable borrow의 차이
C++의 read lock, write lock과 같다. immutable borrow일 때는 read는 가능

***

#### 2. 변수선언시 mut 키워드 위치에 따른 의미분석
> let mut x = 3;  
> let y = &mut x;  
> let mut y = &x;  

* let mut x = 3
: x 그 자신에 대한 수정이 가능하다는 것을 명시. 데이터 자체를 새로 assign하는 것도 가능하다

* let y = &mut x
: x로부터 소유권을 받아오는데, x안의 데이터를 변경할 수 있는 권리까지 함께가져온다.
: y그 자체는 immutable하며, 새로운 데이터를 assign할 수 없다.
: *y = 5와 같이 사용할 수 있으나, 이것은 y가 참조하고 있는 mutable x의 데이터를 변경하는 것이다.

***

#### 3. 함수선언시 mut 키워드 위치에 따른 의미분석 (todo)