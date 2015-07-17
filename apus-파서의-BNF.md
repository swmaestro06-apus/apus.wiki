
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
