
program->declaration-list  
declartion-list -> declaration declaration-list | declaration  
declaration → data-declaration | action-declaration (action-declartion에 대한 BNF는 아직 작성되지 않음)  
data-declartion -> union-declaration | struct-declaration  
union-declaration -> "union" ID { local-declaration-list }  
struct-declaration -> "struct" ID { local-declaration-list }  
local-declaration-list -> local-declaration local-declaration-list | local-declaration  
local-declaration -> type-specifier ID | type-specifier [ num ] ID  
type-specifier -> u8 | u16 | u32 | u64 | s8 | s16 | s32 | s64 | f32 | f64 | c8 | c16 | c32 | str8 | str16 | str32  
... (더 채워야 함)  

  -- 수정사항

program -> data_decl_list | action_decl_list

data_decl_list -> /* empty */ | data_decl | data_decl data_decl_list

data_decl -> struct_union_type ID block_start member_decl_list '}'

struct_union_type -> STRUCT | UNION

block_start -> '{' | CR '{'

member_decl_list -> member_decl | member_decl member_decl_list

member_decl -> type_spec ID | type_spec ID '=' expr | type_sepc array

============

action_decl_list -> /* empty */ | action_decl | action_decl action_decl_list

action_decl -> block_stmt | if_stmt | for_stmt | jump_stmt | expr_stmt | exit_stmt | var_decl_stmt

block_stmt -> block_start action_decl_list_opt '}'

if_stmt -> IF '(' expr ')' block_stmt

for_stmt -> FOR '(' expr_opt ';' expr_opt ';' expr_opt ')' block_stmt

expr_opt -> /* empty */ | expr

jump_stmt -> BREAK CR | CONTINUE CR | RETURN expire_opt CR

expr_stmt -> expr CR

exit_stmt -> EXIT CR

============

 - function_decl 위치 (action ?)
 - CR or ;
 - 배열, 구조체(초기화) 상수 expression내에 포함

### 진행상황
program :

    declaration_list
    ;

declaration_list : 

    declaration
    | declaration declaration_list
    ;

declaration : 

    data_declaration
    | action_declaration_list
    ;

action_declaration_list :
    action_declaration
    | action_declaration action_declaration_list

data_declaration :

    VAR union_declaration
    | VAR struct_declaration
    | VAR type_declaration
    | CR
    ;

type_declaration :

    type_specifier ID
    | type_specifier ID ‘=‘ expression
    | type_specifier array
    ;

array :

    ‘[‘ expression ‘]’ ID
    | ‘[‘ expression ‘]’ ID ‘=‘ arry_expression(..?)
    ;

expression :

    INT_LITERAL
    ;

union_declaration :

    UNION ID ‘{‘ local_declaration_list ‘}’
    | UNION ID CR ‘{‘ local_declaration_list ‘}’
    ;

struct_declaration :

    STRUCT ID ‘{‘ local_declaration_list ‘}’
    | STRUCT ID CR ‘{‘ local_declaration_list ‘}’
    ;

local_declaration_list :

    local_declaration
    | local_declaration local_declaration_list
    ;

local_declaration :

    local_type_declaration
    | CR
    ;

local_type_declaration :

    type_specifier ID
    | type_specifier ID ‘=‘ expression
    | type_specifier array
    ;

type_specifier :

    U8 | U16 | U32 | U64
    | S8 | S16 | S32 | S64
    | F32 | F64
    | C8 | C16 | C32
    | STR8 | STR16 | STR32
    ;

action_declaration : 

    if_stmt
    | for_stmt
    | expression_stmt
    | assignment_stmt
    | break_stmt
    | continue_stmt
    | return_stmt
    | exit_stmt
    | block_stmt
    ;

if_stmt :

    IF expression block_stmt
    | IF expression block_stmt ELSE action_declaration
    ;

for_stmt :

    FOR expression ';' expression ';' expression block_stmt
    ;

expression_stmt :

    expression
    ;

assignment_stmt :

    ID '=' expression
    ;

exit_stmt :

    EXIT expression
    ;

break_stmt :

    BREAK
    ;

continue_stmt :

    CONTINUE
    ;

return_stmt :

    RETURN expression
    ;

block_stmt :

    '{' action_declearation_list '}'
    ;

##Example
```
# 주석은 '#'으로 시작해서, 개행문자가 나올때 까지 지속된다. '\n'

#### ...... ...... ...... ...... ...... ...  . ......
#### .      .    . .  . . .  . . ...    . .  .    .
#### ...... ...... .    . .  . . ...... . ....    .

# 타입 선언은 아래와 같이, 세미콜론은 따로 없다. 
struct ELFHeader {
	u8 integer
}

# 외부 파일 추가
include 'ELFHeader'

# 변수 선언
var ELFHeader h

# 함수 호출
read(h)

# 간단한 if else 문
if h.version == 7 {
	print(h)
	write(h)
}
else if expr {
	# do sth	
}
else {
	abort()
}

# 반복
for [expr]; [expr]; [expr] {
	break
	continue
}

# 강제 탈출 명령
exit [expr]

# 기본 제공 리터럴들
true -> !false
false -> 0
```