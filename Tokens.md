```
AfterLexer:
* NumLit
* Name
* Plus
* Minus
* Star
* Slash
* Caret
* OpenParen
* CloseParen
* Comma
* Eq

AfterParser:
* NumLit // Pushes a number to the stack
* Var    // Looks up a variable and pushes its value to the stack
* Add
* Sub
* Mul
* Div
* Pow
* FuncCall
    - name
    - num_args
* FuncDef
    - name
    - ordered names of arguments
    - body
```