## Formatting
*These are ignored by the lexer.*

| Token | Modules - Layers | Definition |
| :-- | :-- | :-- |
| `  `   "Whitespace" | All | Its whitespace... |
| {} | All | Its a scope decorators. Abuse this for serialization... |
| `NewLine` | All | Differing standards between systems make this complicated... |

## Sectors

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| (Symbol or Parameter Composite) | MIAL, Compiler | Context |
| alias | All | |
| bp | MIAL |  |
| case | CL1 | |
| ct | MIAL, Compiler | |
| fn | MIAL, Compiler | |
| heap | MIAL, Compiler | |
| defer | CL1 | |
| else | MIAL, Compiler | |
| else if | CL[2, 3, 4] | |
| if | MIAL, Compiler | |
| in | Compiler | |
| loop | CL[0,1] | |
| loop if | CL[2, 3, 4] | |
| loop body : if : ; | CL[2, 3, 4] | |
| pub | MIAL |  |
| source | MIAL | |
| stack | MIAL, Compiler | |
| static | MIAL, Compiler | |
| switch | CL1 | |

## Specifiers

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| [] | | |
| align | | |
| goto | MIAL, CL[0, 1] |  |
| label | MIAL, CL0 | |
| pass | CL1 | |
| pub | Compiler |  |
| ret | MIAL, Compiler | |
| ro | CL[0, 1] | |
| struct | MIAL, Compiler | |
| sym | MIAL | |
| val | MIAL | |
| volatile | Compiler | |

## Types

| Token / Expression | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| byte | MIAL, CL0 | 8-bits. Not associated with a type. |
| enum | MIAL, CL0 | Ease of use, enumeration type. An unspecified size will be defined by the handler. |
| enum<u<8-64, DM> or enum# | CL[1, 2, 3, 4] | |
| ptr<8-64, DM> or ptr | MIAL, Compiler | Indirection type. `ptr` defaults to the data model's type. |
| bool<8-64> bool, bool# | Compiler | Boolean type. `bool` defaults to a byte.  |
| u<8-64>, DM> or u# | Compiler | |
| s<8-64> , DM> or s# | Compiler | |
| f<32-64> or f# | Compiler | |
| char<u<8-64> or s<8-64>><encoding (optional)> or char#<encoding (optional)> | MIAL, Compiler | Used for character data, encoding is optional, however if used will enforce the encoding for the data (Note: Will not enforce on MIAL or CL0). |
| fn | MIAL, Compiler | Function | 

## Default Members

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| objalign | | |
| offset | | |
| objpos | | |
| ptr | | |
| size | | |
| stack | | |
| type | | |

## Literals

## Operators

#### Access

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| . | | |
| :: | All |  |

#### Arithmetic

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| + | Compiler | |
| - | Compiler | |
| * | Compiler | |
| / | Compiler | |
| & | | |
| \| | | |
| ~ | | |
| % | | |
| ^ | | |

#### Assignment

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| = | Compiler | Value assignment. |
| += | CL[2, 3, 4] | |
| -= | CL[2, 3, 4] | |
| *= | CL[2, 3, 4] | |
| /= | CL[2, 3, 4] | |
| %= | CL[2, 3, 4] | |
| &= | CL[2, 3, 4] | |
| |= | CL[2, 3, 4] | |
| ^= | CL[2, 3, 4] | |
| ++ | Compiler | Increment. |
| -- | Compiler | Decrement. |
| val | MIAL | |

#### Comparison

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| == | | |
| != | | |
| >= | | |
| <= | | |
| > | | |
| < | | |

#### Declaration

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| : | CL1 | |
| :; | All | Declare a scope of a sector. |
| -> | | |
| sym | MIAL | |

#### Logical

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| and | All | |
| or | All | |
| not | All | |

#### Memory

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| pop | MIAL, CL0 | |
| push | MIAL, CL0 | |
| allocate | MIAL, CL[0, 1, 2] | |
| deallocate | MIAL, CL[0, 1, 2] | |

#### Procedural

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| call | MIAL | |