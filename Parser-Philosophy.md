The ggraph mathematics parser is based on a heavily modified shunting yard algorithm.

The end goal of the expression parser is to take a stream of [tokens](https://github.com/david-callender/ggraph/wiki/Tokens) from the lexer, and rearrange them into RPN-ordered stream which can be evaluated by a basic and fast stack machine.

General mathematical expressions are rearranged in the same way as they would be by an ordinary shunting-yard algorithm, but some special cases apply to allow somewhat easy support of variables as well as functions. These are described below.

It is important that what is a variable and what is a function be very clear to the parser. To that end, the ggraph parser treats all items starting with a lowercase character as variables and all those starting with an uppercase character as functions.

Variables are treated similarly to numbers, except that their value is only known when attempting to evaluate them.

Functions are treated identically when parsing, whether builtin or custom.

The Equals character, used for assignment, triggers special behavior in the ggraph parser. When it is encountered, it can generally be assumed that the operator stack and output stream are in one of two very specific states:
- There is one `FuncCall` token at the top of the operator stack, with a name and number of arguments. There are also a corresponding number of `Var` tokens in the output. The presence of the `FuncCall` token means that the equals operator is being used to define a function. The expression to the right can then be parsed and everything can be packaged up into one `FuncDef` token for the evaluator to handle.
- There is exactly one `Var` token in the output, and nothing else. Here, the expression to the right can be parsed and later evaluated and its result simply assigned into the named variable

The end result of the parser should be a postfix RPN token stream which can be passed into the evaluator.