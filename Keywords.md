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
| pub | MIAL |  |
| source | MIAL | |
| stack | MIAL, Compiler | |
| static | MIAL, Compiler | |
| switch | CL1 | |

## Specifiers

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| () | | MIAL, Compiler | |
| [] | | |
| align 
| call | MIAL | |
| goto | MIAL, CL[0, 1] | |
| label | MIAL, CL0 | |
| not | MIAL | |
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
| byte | MIAL, CL0 |  |
| enum | MIAL, CL0 | |
| enum<u<8-64, DM> or enum# | CL[1, 2, 3, 4] | |
| ptr | MIAL, Compiler | |
| bool | Compiler | |
| u<8-64>, DM> or u# | Compiler | |
| s<8-64> , DM> or s# | Compiler | |
| f<32-64> or f# | Compiler | |
| char<u<8-64> or s<8-64>> or char# | MIAL, Compiler |  |
| fn | MIAL, Compiler | Built-in shorthand of `fn (`no params`) ret null` |
| fn ( `parameters` ) | MIAL, Compiler | Built-in shorthand of `fn (`parameters`) ret null` |
| fn ret Type | MIAL, CL0 |  |
| fn ( `parameters` ) ret Type | MIAL, CL0 | Full function definition. |
| fn -> Type | CL[1, 2, 3, 4] | Built-in shorthand of `fn (`no params`) -> Type` |
| fn ( `parameters` ) -> Type | CL[1, 2, 3, 4] | Full function definition. |

| str<ascii, utf#> or str##code | | |

## Default Members

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| alignment | | |
| offset | | |
| position | | |
| ptr | | |
| size | | |
| stack | | |
| type | | |

## Literals

## Operators

#### Access

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| . | | 
| :: | All |  |

#### Arithmetic

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| + | Compiler | |
| - | Compiler | |
| * | Compiler | |
| / | Compiler | |

#### Assignment

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| = | Compiler | Value assignment. |
| ++ | Compiler | Increment. |
| -- | Compiler | Decrement. |
| val | MIAL | |

#### Comparison

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |

#### Declaration

| Token | Modules - Layers |  Definition |
| :-- | :-- | :-- |
| : | CL1 | |
| :; | All | Declare a scope of a sector. |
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