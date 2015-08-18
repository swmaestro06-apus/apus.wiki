###yyparse()의 재진입성
재진입성은 동일한 함수가 병렬적으로 호출되었을 때 서로 다른 공간을 가지므로 서로 크리티컬 섹션 문제와 같은 오염에 대한 걱정을 할 필요가 없는 경우의 환경으로 디자인 된 것을 의미한다. 

###yyparse() 인자 전달
파서가 yyparse()한수에 재진입을 하기 위해서는 %parse_param 옵션을 추가적으로 사용하면 된다.
```c++
...
%parse-param { 
    argument-declaration 
}
...
```
하나 이상의 argument-declaration은 yyparse()함수의 arguments로써 추가된다.

파서에서 이런 인자들을 추가하는 예를 하나 들어보면,
```c++
%parse-param { 
    int *nastiness 
} 
{ 
    int *randomness 
}
```
이걸 파서가 호출한다면,
```c++
{
    int nastiness, randomness;
    /* 적절한 데이터를 nastiness와 randomness에 저장한다. */
    value = yyparse(&nastiness, &randomness);
 }
```
Grammar에서 예를 들면, expression의 행동은 다음과 같이 할 수 있다.
```c++
expression : 
    ...
    | ... { 
               ...; 
               *randomness += 1;
               ... 
           }
```

###추상 구문 트리 (AST)를 채우기 위한 방법
- C-declaration 파트
```c++
...
typedef sruct _ParserContext {
    CNode* ast;
} ParserContext;
...
```
이때 헤더파일에 정의된 class를 사용할 수 있다.

- Bison declaration 파트
```c++
...
%parse-param {
    ScannerContext* sctx
}
%parse-param {
    ParserContext* pctx
}
...
```
- grammar rule에서 동작
```c++
...
start_symbol :
    rule1 { pctx->ast =  $$; }
    | rule2 { pctx->ast = $$; }
    ;
...
```
이때 yyerror()함수의 인자도 수정해 줘야 한다.
```c++
int yyerror(ScannerContext *sctx, ParserContext* pctx, char *s) {
    ...
}
```
- yyparse()함수를 호출하는 함수에서는 다음과 같이 행동하면 된다.
```c++
ScannerContext sctx;
ParserContext pctx;
pctx.ast = NULL;
yyparse(&sctx, &pctx);
if(pct.ast != NULL) {
    AST 작업
}
```