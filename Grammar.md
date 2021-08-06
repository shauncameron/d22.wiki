# Grammar

---

The grammar for d22 is (I believe) quite simple to use and keep track of. For simplicities sakes, I have split this grammar page into two main sections, that being the actual grammar and the syntax.

## Grammar

|      Name       |       Alias       | Parsing Order |
| :-------------: | :---------------: | :-----------: |
|   Expression    |   <expression>    |       0       |
| Sub Expression  | <sub expression>  |       1       |
|    Selector     |    <selector>     |       2       |
|  Boolean Term   |    <bool term>    |       3       |
|     Term 5      |     <term pm>     |       4       |
|     Term 4      |     <term md>     |       5       |
|     Term 3      |    <term pwfd>    |       6       |
| Expanded factor | <expanded factor> |       7       |
|     Factor      |     <factor>      |       8       |

The parsing order of a 'Grammar' is the order in which it is checked at parse time. For example, the parser begins its check at Expression; It may then continue to Sub Expression which may then continue to Selector and etc. You will see in the Syntax section of the page that failing to match any case bar for the lowest case there is, will go to the next possible case for the expression to follow. 

Although not supported by the parser or interpreter itself, it should be noted that there is a method for chaining statements should it be used or expected: [`roll_block(string: str, symbols: SymbolTable)`](). This method checks for <strong><a style="color:pink">\n</a></strong> and <strong><a style="color:pink">;</a></strong> and handles each accordingly.

## Syntax

* ### Expression

  |   Alias    |                Syntax                 |                   Description                    |
  | :--------: | :-----------------------------------: | :----------------------------------------------: |
  | <sequence> | <sub expression> "," <sub expression> | A sequence expression or sequence of expressions |
  |            |           <sub expression>            |                                                  |

* ### Sub Expression

  |       Alias       | Syntax                                                       |                         Description                          |
  | :---------------: | :----------------------------------------------------------- | :----------------------------------------------------------: |
  |     <frozen>      | "#" <expression>                                             |          A frozen expression, regarded as tangible           |
  |   <assignment>    | <identifier> "=" <expression>                                |            Assigns an expression to a given name             |
  | <condition chain> | "?" <expression> ":" <expression> ("?" <expression> ":" <expression>)? "??" <expression> | "?" is "if"; proceeding that until "??", "?" is "elif"; "??" is else; ":" is then |
  |       <not>       | "!" <expression>                                             |             Opposite boolean to expression bool              |
  |      <drop>       | "d" <expression> ("?" <expression>)?                         | Iterates (If possible) to decide to drop value from expression (If possible) |
  |    <negative>     | "-" <expression>                                             |          Opposite number value to expression value           |
  |                   | <selector>                                                   |                                                              |

* ### Selector

  |   Alias   | Syntax                                                   |                         Description                          |
  | :-------: | -------------------------------------------------------- | :----------------------------------------------------------: |
  | <highest> | "h" <number> ":"? <expression>                           |            The highest <number> from <expression>            |
  | <lowest>  | "l" <number> ":"? <expression>                           |            The lowest <number> from <expression>             |
  | <random>  | "r" <number> ":"? <expression>                           | A random sequence of up to <number> items from <expression>  |
  |   <all>   | "a" ":"? <expression> "?" <expression> "??" <expression> | All items from an <expression> if they match <expression> following "?" |
  |           | <bool term>                                              |                                                              |

* ### Bool Term

  |       Alias        | Syntax                   |                        Description                        |
  | :----------------: | ------------------------ | :-------------------------------------------------------: |
  |    <less than>     | <term pm> "<" <term pm>  |         Comparison of left being less than right          |
  |    <more than>     | <term pm> ">" <term pm>  |         Comparison of less being more than right          |
  | <less than equals> | <term pm> "<=" <term pm> |   Comparison of left being less than or equal to right    |
  | <more than equals> | <term pm> ">=" <term pm> |   Comparison of left being more than or equal to right    |
  |  <compare equals>  | <term pm> "==" <term pm> |          Comparison of left being equal to right          |
  | <compare n equals> | <term pm> "!=" <term pm> |        Comparison of left not being equal to right        |
  |       <and>        | <term pm> "&" <term pm>  | Comparison of (typically) left and right bools being true |
  |        <or>        | <term pm> "\|" <term pm> |  Comparison of (typically) left or right bool being true  |
  |                    | <term pm>                |                                                           |

* ### Term 5

  |  Alias  | Syntax                  |                       Description                        |
  | :-----: | ----------------------- | :------------------------------------------------------: |
  | <plus>  | <term md> "+" <term md> |   (Typically) addition of right number to left number    |
  | <minus> | <term md> "-" <term md> | (Typically) subtraction of right number from left number |
  |         | <term pwfd>             |                                                          |

* ### Term 4

  |   Alias   | Syntax                  |                        Description                        |
  | :-------: | ----------------------- | :-------------------------------------------------------: |
  | <multply> | <term md> "*" <term md> | (Typically) exponentiation of left number by right number |
  | <divide>  | <term md> "/" <term md> |    (Typically) division of left number by right number    |
  |           | <term pwfd>             |                                                           |

* ### Term 3

  |   Alias   | Syntax                                   |                         Description                          |
  | :-------: | ---------------------------------------- | :----------------------------------------------------------: |
  | <multply> | <expanded factor> "**" <expanded factor> |  (Typically) exponentiation of left number by right number   |
  | <divide>  | <expanded factor> "//" <expanded factor> | (Typically) floor (whole number) division of left number by right number |
  |           | <expanded factor>                        |                                                              |

* ### Expanded Factor

  |        Alias        | Syntax                                      |                         Description                          |
  | :-----------------: | ------------------------------------------- | :----------------------------------------------------------: |
  |    <annotation>     | <factor> "[" `.*` "]"                       |        Annotates whatever the AST node on the left is        |
  | <timid assignment>  | <identifier> ":=" <factor>                  | Assigns a value to an immediate factor as opposed to an expression |
  | <pt conditionchain> | <factor> "?" <expression> "??" <expression> | A parse time expression chain for ease of use, does not support elifs |
  |                     | <factor>                                    |                                                              |

* ### Factor

  |         Alias          | Syntax                     |                         Description                          |
  | :--------------------: | -------------------------- | :----------------------------------------------------------: |
  |    <new expression>    | "(" <expression> ")"       | Specifies new expression within factor for operative ordering |
  |      <dice roll>       | `[0-9]*d[0-9]+`            |         An amount of a specific type of dice to roll         |
  |        <number>        | `-?([0-9]*\.?)?[0-9]+`     |   An optionally negative and/or optionally decimal number    |
  |      <identifier>      | `_[a-zA-Z_]+[a-zA-Z0-9_]*` |    A variable name used for referencing and/or assignment    |
  |        <lambda>        | "$" <expression>           | A node which will be re-evaluated each time it's value is checked |
  |  <contextual result>   | "."                        |      The latest non-boolean to be evaluated at runtime       |
  |  <contextual lambda>   | "^"                        |       The latest independent expression to be entered        |
  | <positive ineffectual> | "~"                        | A value that does not affect anything that it interacts with, with the exception of returning positive on boolean type results |
  | <negative ineffectual> | "~~"                       | A value that does not affect anything that it interacts with, with the exception of returning negative on boolean type results |

