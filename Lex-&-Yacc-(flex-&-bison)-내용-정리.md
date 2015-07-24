##Bison

###Bison 문법의 구조
Bison문법은 4개의 세션으로 나뉜다.
```c++
%{
  Prologue
%}

Bison declarations

%%
Grammar rules
%%

Epilogue
```

###Prolouge section
  프롤로그 섹션은 함수정의와 매크로함수, grammar rules에서 사용될 변수들을 정의한다.
  c언어 정의는 %{ %}를 통해 yyparse정의에 앞서서 #include와 같은 헤더파일을 정의할 수 있다.
  만약 c 명세가 필요없다면 생략할 수 있다.

    ex)
```c++
%{
  #include <stdio.h>
  #define _BISON
%}

%{
  void printf_val (FILE *, int);
%}

...
```

###Bison Declarations section
terminal, nonterminal 심볼에 대한 정의를 포함. 몇가지 Declaration을 살펴보면,

* %union

유니온은 sementic value를 위한 데이터 공용체. C에서 union과 동일.

    ex)
```c++
%union {
  double val;
  symrec *tptr;
}
```

* %require

`%require "version"` - 
"version" 표기된 bison버전으로 문법을 진행한다. 요구에 맞는 버전 없을시 에러와 함께 종료.

* %token

`%token name` - 
가장 기본적인 토큰을 선언하는 방식. yylex()에 자동으로 토큰 code번호 #define형태로 생성해준다.

    ex)
```c++
%token arrow "=>" /* string형태의 토큰을 선언 */
%token <val> NUM  /* NUM이 val타입으로 선언됨 */
```

* %left, %right, %nonassoc

`%left, %right, %nonassoc  symbols.. || <type> symbolls..` - 
left와 right는 결합방향을 정의.
%nonassoc는 결합법칙적용 안됨. 

    ex)
```c++
%left  '+' '-'
%left  '*' '/'
%right '='
%nonassoc  UMINUS /* unary operator의 정의로 결합법칙이 적용이 안된다.  */
```
위와 같이 기술하면, + - * / = 의 우선순위는 + - 가 가장 낮고, * /가 그것보다 높고, 대입연산자 = , 부호연산자인 UMINUS가 가장 높은 우선순위를 가진다.
또한 +나 -, *, /는 왼쪽으로 결합법칙을 가지고, 대입연산자 =는 우측으로 결합법칙을 따른다.

* %type

`%type <type> nonterminal...` - 
%union에서 value types를 정의했을 때는 반드시 type에 명시해줘야 함.

* 그 외...

이 외에도 다양한 Declaration이 존재.

http://www.gnu.org/software/bison/manual/html_node/Declarations.html#Declarations
에서 더많은 선언문 참조.

###Grammar rules section
하나이상의 Bison문법 규칙이 존재. 첫번째 %% 이후에 시작되며 하나이상의 문법이 필수. 
Grammar 규칙으로는,

* Rules Syntax
Bison은 다음과 같은 일반적인 형태의 문법 규칙을 가진다.

`result : components ... ;`

result는 규칙을 정의하는 비종단 심볼이다. components는 종단심볼과 비존단 심볼을 모두 포함한다.
이때 symantics룰에 부합한다면, action을 취할 수 있다. action은

`{ C statements }`

와 같이 C로 구성된 명령을 수행한다.

만약 reuslt가 다수의 규칙을 따른다면, 수직바 '|' 를 통해 표시한다.

    ex)
```c++
result:
  rule1-comp...
  | rule2-comp...
  ...
  ;
```

* Recursive rules
비종단 심볼로부터 시작해 위에서 아래로 분리하는 Top-Down Approach방식으로 수행된다. 이때 자기자신이 grammar요소
에 하나씩 포함되어있는 경우를 Recursive하다고 한다. 

    ex)
```c++
-left recursion
  expseq1:
    exp
  | expseq1 ',' exp
  ;

-right recursion
  expseq1:
    exp
  | exp ',' expseq1
  ;
```

###Epilogue section
프롤로그는 섹션은 시작할때 parser implementation file에 복사된다.
이때 yylex와 yyerror와같은 이미 정의된 함수의 사용을 필요로 한다면 이미 정의가 되어있더라도, 함수 선언하고 사용하면 된다.
Bison parser는 'yy'나 'YY'로 시작되는 매크로, 식별자를 가진다. 변수 이름을 지을때 이런 규칙은 피해야한다. 이런 미리 정의되어있는 함수들이나 변수들을 C-language Interface 라 한다.

###C-language Interface
C언어의 함수로 미리 정의된 함수는 아래와 같이 다양하게 있다. 주요한 함수를 먼저 설명하면,

  1 .  Parser Function으로 yyparse로 선언된 함수가 있다.

`Function int yyparse(void)`

yyparse가 하는 역할은 token을 읽고, actions를 실행시키고, 파일의 끝을 만나거나 syntex error발생할때 return시켜준다.
yyparse함수는 int형으로 반환되며, 만약 에러없이 값이 잘 반환되었다면 0으로 리턴된다.
만약 syntax에러의 경우에는 1을 반환하고 메모리문제의 에러가 발생했을 시 2를 반환한다.

    ex)
```c++
main() {
  yyparse();
}
```

  2 .  yylex()
yylex는 lexical analyzer 함수이다. yylex의 역할은 input stream으로 부터 들어온 토큰을 알아보고, parser에 넘기는 역할을 한다.
만약 yylex를 사용하기 위해서 bison의 -d 옵션을 통해서 헤더파일을 분리시켜 파일을 생성할 수 있다.
이때 헤더파일의 이름은 `'name.tab.h'` 와 같은 이름으로 생성되며, lex파일에서 정의하여 bison과 flex간 의사소통을 할수 있다.

※ yyparse가 yylex()함수 사용하는 방식
yylex는 #define형태로 생성된 Bison Declaration들의 토큰 코드번호를 반환하고, 0이나 음수는 파일의 끝을 의미한다. (lex에 의해 만들어진 lexer의 시작은 yylex()라는 함수를 호출하면서 시작한다. 특정 패턴이 토큰에 매치했을 때 실행되는 c코드는 yylex()의 결과값을 호출함수에 리턴하는 return문을 포함 할 수 있다.

    ex)
```c++
    lex_rules1 {return ADD;} /* bison에서 정의한 ADD의 토큰 코드번호를 반환 */
    lex_rules2 {return 10;}  /* 숫자를 리턴가능 하지만 좋은 방식은 아님 */
```

  3 .  yyerror()
yyerror는 토큰을 읽어들일 때 syntax error를 발견해낸다. syntax error가 발생하면 yyparse에 의해서 에러발생한 토큰을 넘겨받으면서 yyerror가 호출된다.

    ex)
```c++
void yyerror (char const *s) {
  fprintf (stderr, "%s\n", s);
}
```






##Lex
-
###Lex 문법의 구조
lex프로그램은 크게 세부분으로 구분된다.
  * Define section
  * Rules section
  * User subroutine section

    ex)
```c++
%{
  Define
%}

lex Define

%%
Rules
%%

User subroutine
```

###Define section

정의절은 리터럴 블록, 정의, 내부 테이블 선언, 시작조건, 변환 등을 포함할 수 있다. 공백으로 시작하는 행은 C 파일에 복사될 때 공백이 제거된다. 이는 주로 /*  */ 로 둘러싸인 주석을 포함할 때 앞의 공백을 제거하기 위한 기능이다.

###Rules section
C코드는 생성된 C 파일에 그대로 복사된다. 규칙절의 처음 부분에 존재하는 행들은 생성되는 yacc() 함수의 처음 부분에 놓이며, 반드시 패턴과 관련된 코드 및 스캐너에 대한 초기화 코드에서 사용되는 변수들의 선언을 담고 있어야 한다. 
다른 부분에 있는 C 코드는 생성되는 C 파일에 임의의 위치로 복사되며 주석만을 담아야 한다(이방법으로 규칙절에서 동작코드 바깥 부분에 주석을 붙일 수있다). 
패턴행은 패턴을 담고 있으며, 각 패턴 뒤에는 약간의 공백과 패턴이 매치했을 때 실행될 C 코드가 존재한다. 
만약 C 코드가 한 문장 이상이어서 여러행으로 이루어 진다면 반드시 `중괄호({ })` 안에 담아야 한다.

규칙절의 구성은
```c++
어휘규칙1   공백   c코드1
어휘규칙2   공백   c코드2
.
.
.
어휘규칙n   공백   c코드n
```
이런식으로 구성된다.
하나의 예를 들면,

`[\t ]+ ;`

에서 [\t ]가 어휘 규칙이 되고, 중간에 공백이 들어간다. 마지막으로 ; 부분이 c코드이다.
예시의 코드는 공백이 입력으로 들어오면 아무런 action을 취하지 않겠다는 뜻이다.

###User subroutine
사용자 서브루틴절의 내용은 렉스를 통해서 C 파일에 그대로 복사된다. 이 절은 보통 규칙에서 호출하는 루틴을 담고 있다. 만약 input(), unput(), output(), ywrap() 을 `재정의 한다면` 새로운 버전이나 지원 서브루틴이 이 절에 존재해야 한다.

큰 프로그램에서는 Lex file을 수정했을 때 다시 컴파일해야 하는 코드의 양을 줄일수 있도록, 사용자 서브루틴절이 아닌 별도의 파일에 코드를 담는것이 더 바람직 하다.

이때 main()함수를 정의하지 않는다면 다른파일(yacc파일)에서 정의한 main()함수를 수행하게 될 것이다.

###Lex의 정규 표현식
정규식은 메타언어를 사용한 패턴의 description을 말한다. lex에서 특별한 의미를 지니는 기호들을 표시하면,
```c++
     문자         /                                          의미
A-Z, 0-9, a-z    / 패턴의 일부를 구성하는 문자와 숫자. 
.                / \n을 제외한 어느 문자와도 일치. 
-                / 범위를 표시할 때 사용. 예: A-Z은 문자 A부터 Z까지를 의미. 
[ ]              / 괄호 안의 어느 문자와도 일치. 첫 문자가 ^이면 부정 패턴을 나타냄. 예: [abC]는 a,b 혹은 C와 일치. 
*                / 선행 패턴의 발생이 0 이상. 
+                / 선행 패턴의 발생이 1 이상. 
?                / 선행 패턴의 발생이 0 또는 1 일 때 일치. 
$                / 패턴의 마지막 문자가 행 종료일 때 일치. 
{ }              / 패턴이 나타날 수 있는 횟수를 표시. 예: A{1,3}은 A가 1회나 3회 표시 가능을 의미. 
\                / 메타 문자를 피하기 위해 사용. 또한 이 표에 규정된 문자의 특별한 의미를 제거하는데 사용. 
^                / 부정. 
|                / 수식의 논리합. 
"<some symbols>" / 문자 그대로의 의미. 메타 문자 보류. 
/                / 표현이 계속되는 경우에 한하여 선행 패턴과 일치. 예: A0/1은 A01이 입력일 경우에 한하여 A0와 일치. 
( )              / 일련의 정규식을 그룹화.
```

토큰 선언 예제 
```c++
토큰      / 관련 수식                           / 의미
number    / ([0-9])+                           / 숫자가 1회 이상 발생 
chars     / [A-Za-z]                           / 임의 문자 
blank     / " "                                / 1개의 블랭크 스페이스 
word      / (chars)+                           / chars가 1회 이상 발생 
variable  / (chars)+(number)*(chars)*( number)*  
```

###LEX에서 제공되는 변수와 함수
Lex는 여러 정보를 제공하고 복잡한 기능을 수행하는 프로그램 작성할 수 있는 다양한 함수와 변수를 포함한다.
* Lex의 변수
```c++
yyin     / FILE* 유형과 관련이 있으며, lexer가 구문 해석 중인 현재 파일을 가리킨다.  
yyout    / FILE* 유형과 관련 있으며, lexer의 출력이 작성될 위치를 가리킨다. 
           기본값으로, yyin과 yyout는 표준 입출력.
yytext   / 일치 패턴의 텍스트가 이 변수에 저장된다.(char*) 
yyleng   / 일치 패턴의 길이를 제공한다. 
yylineno / 현재 행 숫자의 정보를 제공한다. (lexer가 지원할 수도 있고 안 할 수도 있다.) 
```

* Lex의 함수
```c++
yylex()       / 분석 시작하는 함수. Lex가 자동으로 생성.  
yywrap()      / 이 함수는 파일( 혹은 입력)의 끝에 호출된다. 이 기능이 1을 반환하면 파싱은 정지한다. 따라서 이 함수는 다중 
                파일의 파싱에 사용될 수 있다. 코드는 세번째 섹션에서 작성되어 다중 파일이 파싱된다. 말하자면 모든 파일이
                파싱될 때까지 yyin 파일 포인터가 상이한 파일을 가리킨다는 전략이다. 마지막에 yywrap()가 구문 해석의 종료
                를 가리키기 위하여 1을 반환한다. 
yyless(int n) / 이 함수는 판독 토큰의 'n' 문자를 제외한 모든 것을 밀어낸다. 
yyless(int n) / 이 함수는 판독 토큰의 'n' 문자를 제외한 모든 것을 밀어낸다. 
yymore()      / 이 함수는 Lexer에게 현재의 토큰에 다음 토큰을 부가하도록 지시한다.
```
##Lex와 Bison을 연동한 계산기 예제
###simple_cal.y

```c++
%{
#include <stdio.h>
#include <stdlib.h>
%}
%union {
    double double_val;
}
%token<double_val> NUMBER
%left ADD SUB
%left MUL DIV
%left OPEN CLOSE
%token CR
%type<double_val> expression primary_expression
%%
line_list
    :line
    |line_list line
    ;
line
    :expression CR { printf(" =  %lf\n", $1); }
    | CR
    ;
expression
    :primary_expression
    |expression ADD expression { $$ = $1 + $3; }
    |expression SUB expression { $$ = $1 - $3; }
    |expression MUL expression { $$ = $1 * $3; }
    |expression DIV expression { $$ = $1 / $3; }
    ;
primary_expression
    :NUMBER
    | OPEN expression CLOSE { $$ = $2; }
    ;
%%
int yyerror(char const *str) {
    extern char *yytext;
    fprintf(stderr, "parser error near %s\n", yytext);
    return 0;
}

int main(void) {
    extern int yyparse(void);
    extern FILE *yyin;

    yyin = stdin;
    if(yyparse()) {
        fprintf(stderr, "Error!\n");
        exit(1);
    }
}
```

###simple_cal.l
```c++

%{
#include <stdio.h>
#include "y.tab.h"

int yywrap(void) {
    return 1;
}
%}
%%
// 다양한 수식 기호들 문법 정의
"+"  { return ADD; }
"-"  { return SUB; }
"*"  { return MUL; }
"/"  { return DIV; }
"("  { return OPEN; }
")"  { return CLOSE; }
"\n" { return CR; }

// 자연수 혹은 소수를 찾아내는 lex문법
([0-9]+)|([0-9]*"."[0-9]+) {
    double temp;
    sscanf(yytext, "%lf", &temp);
    yylval.double_val = temp;
    return NUMBER;
}
[\t ]+ ;          // 공백을 만나면 아무런 행동을 하지 않음을 명시
. return EOF;     // 숫자, 수식 외의 단어를 만나면 강제 종료
%%
```

###Makefile
```c++

LEX = lex
YACC = yacc -d

CC = cc

simple_cal: y.tab.o lex.yy.o
	$(CC) -o simple_cal y.tab.o lex.yy.o -ll -lm

lex.yy.o: lex.yy.c y.tab.h

y.tab.c y.tab.h: simple_cal.y
	$(YACC) -v simple_cal.y
lex.yy.c: simple_cal.l
	$(LEX) simple_cal.l
clean:
	-rm -f *.o lex.yy.c *.tab.* simple_cal *.output
```