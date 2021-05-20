# Handler Definitions
| Token | Modules - Layers | Definition |
| :-- | :-- | :-- |
| Symbol | All | Named addressable defined unit of contextual reference for implementation. |
| Members | All | | 
| Context | | A symbol that acts as a named scope for other symbols. |

## Formatting
*These are ignored by the lexer.*

| Token | Modules - Layers | Definition |
| :-- | :-- | :-- |
| Whitespace | All | |
| {} | All | |
| \n | All | |

## Sectors

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| :; | All | |
| alias | All | |
| bp | MIAL |  |
| case | CL1 | |
| ct | MIAL, Compiler | |
| fn | MIAL, Compiler | |
| heap | MIAL, Compiler | |
| defer | CL1 | |
| else | MIAL, Compiler | |
| if | MIAL, Compiler | |
| in | MIAL, Compiler | |
| loop | CL[0,1] | |
| source | MIAL | |
| stack | MIAL, Compiler | |
| static | MIAL, Compiler | |
| switch | CL1 | |


## Specifiers

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| :: | All |  |
| () | | MIAL, Compiler | |
| . | | |
| align 
| call | MIAL | |
| goto | MIAL, CL[0, 1] | |
| label | MIAL, CL0 | |
| not | MIAL | |
| pass | CL1 | |
| pub | MIAL, Compiler |  |
| ret | MIAL, Compiler | |
| ro | CL[0, 1] | |
| struct | MIAL, Compiler | |
| sym | MIAL | |
| val | MIAL | |
| volatile | Compiler | |

## Types

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| byte | MIAL, CL0 |  |
| 

## Literals

## Operators

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| = | Compiler | Value assignment. |
| allocate | MIAL, CL[0, 1, 2] | |
| deallocate | MIAL, CL[0, 1, 2] | |
| call | MIAL | |
| not | MIAL | |
| pop | MIAL, CL0 | |
| push | MIAL, CL0 | |
| sym | MIAL | |
| val | MIAL | |

