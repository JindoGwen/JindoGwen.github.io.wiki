'' -> 문자  'string' 으로 부른다  ,
1234 :숫자  "number" 로 부른다, 
null :  의도적인 빈값을 넣을때 사용 , 
undefined : 빈값을 넣을때 사용 , 
false , true , -> 참과 거짓 ,

{}->객체 
[]->배열 ->[1, 2, 3, 4, 5] js 는 0 부터 숫자를 시작한다. 

* 곱하기
/ 나누기
% 나머지 값

function : function 요리 (재료){}

2.var (변수),let , const 뒤에 쓸수 있는것과 없는것 
             1. 문자 (공백x)
            2. 숫자를 앞에쓰면  안됨 (01~~)
            3.  $ ,_  사용가능
            4. 예약어는 쓸수 없다. (letm const , function, this , if ,for 등등 )
 기억해라 : var acv = 'ab';  ->  let(변수) , const (상수 :변화하지 않는 변수를 선언할 땐 )로 사용할수 있다.(자바로 가면서 let 과 const 로 var 를 대체사용한다. )
let (변수 ) --- >  숫자 
ex ) let abc; -> 선언했다 
     abc= "James " -> 할당한다.
const (상수 :변하지 않는 값)---> 함수. 엘리먼트를 잡는다. 
ex ) const abc ="James" -> 선언과 할당을 동시에 되어야한다. 
     const A =  1. 숫자 
                2. '문자' 
                3. 참 ,거짓 
                4.undefined (값이 없다)
                5.null (값이 없다) 
 
2. 연산자 
1. 대입 연산자. =/+= 
2. 산술연산자 : + - * / % 
3. 논리연산자 : ! (부정 not) , &(and) || (or) 
4. 비교연산자 : == , === > < <= >= 
5. 증감연산자 : A++ ++ A ( 1을 더해라 )



Js - 니꼬샘

숫자는 12345
문자는 ' 문자 ' "문자" `문자` -> string 

console.log( );
console.print() ;

const a  =5;
const b =
JS 에서는 이름을 지을때 공백을 주면 안됨 ,myName 이런식으로 카멜 방식으로 지어준다.
_(스네이크 방식)추천을 안함.

const (상수) 
let (변수)

let myName='jun' 
myName='ho' 이런게 가능  const 는 변경 불가
var = 예전것이나 여전히 사용하는 곳이 있음 let 처럼 변경이 가능 함
var a = 123 
a =456 
const 를 주로 쓰고 let 은 가끔 var 는 쓰지 않는다. 

boolean : true or false, 
const amIfat =true; 

null = 아무것도 없는 상태로 채워짐 ->자연적으로 만들어지는게 아니라 여기 자바스크립트엔 아무것도 
없다라고 말하고 싶을때 사용. 
undefined = let someting; => 값을 아무것도 추지 않았을때 즉 정의되지 않음 (비어있음)

array 배열 
const dayOfweek =[ 1,2,3,'jun',false ]
console.log ( daysOfweek [ 5]  )->컴퓨터는 숫자를 1부터세지 않고 0부터 센다 5번째 값을
알고 싶다면 4를 쓰면 됨 

dayOfweek.push("sun"); ->배열에 요소를 추가하고 싶을때 사용 (마지막 배열로 들어감)

object 
const player ={ name:"nico",points:10, fat: true, }  -> 콘솔로 보면 안에 있는 모든 것들이 나옴 
console.log(player.name); -- 여기서 player 를 { } 묶어서 property를 만들어 줬다 -> 콘솔로 보면 nico가 나옴 
player.name = > player 라는 object 에 name 이라는 것이 있다. 
console.log(player["name"]); ->가능 

functions part one 

functions 은 캡슐화 해서 여러번 사용할수 있게 해주는 거라고 생각해라.
function sayHello ( ) { 실행할 코드 블록 sayHello 를 작성할때마다 실행되는 구간
console.log("hello")
 }

sayHello ( ); -> console 안에 hello 가 실행된다. 

function sayHello (  A , B  ) {    console.log ( A , B  ) ;  }

sayHello ( 'Jun' 100  ) ;



