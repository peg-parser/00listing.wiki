## Lists

### Link only

- [PEG-SQL](https://gist.github.com/iGarym/28a1365febb3951d992e47694c75d32d) (gist, simple)
  > peg sql grammar (gist, simple)

- [anisbhsl/sql.peg](https://gist.github.com/anisbhsl/b0026cb9eb5b23d6890b4bf923736e9d) (gist)
  > PEG parser for SQL queries (Select and Insert) in Go (gist)

- [Sqllite PEG parser to support BigQuery SQL syntax](https://stackoverflow.com/questions/50249374/sqllite-peg-parser-to-support-bigquery-sql-syntax/) (stackoverflow-question)


### With Details

- [A PEG parser generator for Go](https://github.com/peg-parser/00listing/wiki/List%3A-Parser-Doc-Collections/_edit#a-peg-parser-generator-for-go)

- [A PEG parser generator for Go - reddit](https://github.com/peg-parser/00listing/wiki/List%3A-Parser-Doc-Collections/_edit#a-peg-parser-generator-for-go---reddit)

- [Simple SQL Parser](https://github.com/peg-parser/00listing/wiki/List%3A-Parser-Doc-Collections/_edit#simple-sql-parser)



## Details

### Any good lexer libraries out there?
https://www.reddit.com/r/golang/comments/8gdewx/any_good_lexer_libraries_out_there/

I'm rewriting one of my applications and don't want to reuse my old, clunky, hand-written lexer. Is there a good library out there for writing some fairly complicated grammars?

I've found https://github.com/alecthomas/participle, but am having trouble figuring out how to use it. Also not a big fan of using tags/reflection.

Are there any other libraries out there for lexing and generating tokens? The grammar doesn't really matter.

**Bake_Jailey** 4 yr. ago

To give you more things to look at:

- Rob Pike's lexer talk: https://www.youtube.com/watch?v=HxaD_trXwRE
- Some parser/lexer libraries:
  * https://github.com/goccmack/gocc
  * https://github.com/pointlander/peg
  * https://github.com/prataprc/goparsec

Some of that might be useful, but some not. gocc is great, and does let you generate just a lexer.

**ChrisTrenkamp** OP 4 yr. ago

Rob Pike's talk is what I based my old lexer on. It's great when you're implementing your own grammars, but when you're implementing a spec, you need something to verify you've implemented it correctly.

**Dummies102** 4 yr. ago

I have to recommend a PEG parser. I've used https://github.com/mna/pigeon with some success. Very easy to use. It's not quite what you're asking for, but unless you need left-recursion, it should probably work.

### [A PEG parser generator for Go](https://www.0value.com/a-peg-parser-generator-for-go)

> I spent the last few weeks working on a PEG-based parser generator for Go (think compiler-compiler, à la yacc/bison). It gave birth to pigeon, a Go command-line tool that parses a PEG file and generates Go code that can parse input based on the source grammar.


### [A PEG parser generator for Go - reddit](https://www.reddit.com/r/golang/comments/32filp/a_peg_parser_generator_for_go/)

* I was recently looking for a PEG generator and Pigeon, despite being brand new, is leagues more stable and usable than any of the alternatives. About the only real issue is that the error reporting is poor to nonexistent. Eg. "No match" (7 yr. ago)

* Can you give a short comparison to github.com/pointlander/peg ?
  - I don't know this one much - I know of it - but I think it was more a port of a C generator, while pigeon is based on peg.js, so syntax and features seem to vary a bit. I don't know if this one supports unicode, and literals are not as in Go. Can't really give an in-depth comparison though, as I said I only know what's in the README, basically.
  - I have used this (pointlander/peg), but switched to pigeon. I had the following issues:
    * Failure to parse my .peg grammar with no indication where the error occurred.
    * Generated invalid code with a switch on a byte with a case of '<nil>'.
    * The source is ... very difficult to comprehend. I tried to write some patches but gave up :(

### [Simple SQL Parser](https://medium.com/@taozhi8833998/simple-sql-parser-d7a5c9c36254)

We developed a simple [SQL parser](https://github.com/taozhi8833998/node-sql-parser). Nodejs is the main language that I used to develop, so we choose the [peg.js](https://pegjs.org/):  

We separate the authority into three parts: take the table authority as an example, the column authority is similar

* SQL type: it could be _select_, _update_, _insert_ or _delete_
* database name: it could be null or string indicate the database name the SQL visited
* table name: the table name that the SQL visited
