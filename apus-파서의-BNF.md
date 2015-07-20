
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


###Example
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