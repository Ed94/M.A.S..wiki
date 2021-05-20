This is a prototype compile module layer used for producing an mvp of MAS. It mixes some of the conceptual setup of CL0 and CL1 to produce the easiest working proof-of-concept of the language from existing toolchains.

## Tokens

## Parsing

Statement parsing is limited to CL0/1's 1 action per statement. The only composite action allowed is operator to assignment. However no composite operators will be supported. 
Every statement must end with a `;`.   
All sectors and specifiers must use the scope declarator syntax: `: body ;`.

## C++

CLX should directly be translatable to C++. (C is too much of a pain for an mvp.)