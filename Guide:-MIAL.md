# MIAL: Machine Instruction Abstraction Layer.

This is a module with a single layer. Its only intended to be used sparsely as an auxiliary layer with use in hand-written implementation and mainly as a backend code generation. MIAL acts an explicit way to define any sort of direct intention for direct translation to a target ISA or IR, while also being easy on the eyes (relatively speaking).

## Sectors

| Token | Definition |
| :-- | :-- |
| bp | Superficial scope that behaves similar to a bp file for the compiler module. |
| source | Superficial scope that behaves similar to a source file for the compiler module. |
| pub | Specifier that allows symbols define to be exposed to other contexts. | 
| static | Used to manipulate the static data section. |
| fn | Used to define a procedure's execution. |
| stack | Used to define stack symbols and manipulate the stack. |
| if | Conditional scope. |



## Syntax



