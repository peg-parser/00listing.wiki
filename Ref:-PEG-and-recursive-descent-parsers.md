
## Which Parsing Approach?
https://tratt.net/laurie/blog/entries/which_parsing_approach.html

I spent quite a while [dabbling with PEG parsing](https://tratt.net/laurie/research/pubs/html/tratt__direct_left_recursive_parsing_expression_grammars/) (which is recursive descent in disguise) before eventually realising that was going to cause me different, but no less severe, problems relative to generalised parsing.

\[1\] Parsing Expression Grammars (PEG)s and "parser combinators" in some functional languages are just recursive descent parsers in disguise.

\[2\] My favourite example of this is best expressed as a Parsing Expression Grammar (PEG):
    
    r <- a / ab 

or as a hand-written recursive descent parser:
    
    def r(s, i): if i + 1 < len(s) and s[i] == "a": return ... elif i + 2 < len(s) and s[i] == "ab": return ...

Both of these parsers successfully parse the string '`a`' but fail to parse the string '`ab`'. As soon as '`a`' is matched, the rule succeeds, which leaves '`b`' unmatched; neither parser tries to match '`ab`' directly.  

`. . .`

\[10\] From least to most expressive we thus have: regular expressions, LL, LR, unambiguous, CFG. In other words, regular expressions are a strict subset of LL, LL a strict subset of LR, and so on. The most complete description of the hierarchy I know can be found in p89 of [Alexander Okhotin's talk](https://users.math-cs.spbu.ru/~okhotin/talks/grammars_lata_talk.pdf) (where arrows mean "more expressive" and "ordinary" means "CFG"). Note that recursive descent doesn't fit into this hierarchy at all --- formally speaking, we know that it accepts a disjoint set of languages relative to CFGs, but, because PEGs have no underlying theory that we know of, we are unable to precisely define that set further.

Another interesting case is the [ALL(\*)](http://www.antlr.org/papers/allstar-techreport.pdf) algorithm which underlies [ANTLR](https://www.antlr.org/). ALL(\*) accepts a strict superset of LL (including many ambiguous grammars), but is disjoint with LR since ALL(\*) doesn't support left-recursion. However, ANTLR can remove direct left-recursion before invoking ALL(\*), so some grammars that might seem impossible to parse with ALL(\*) can in fact be parsed by it. Bearing in mind that we're talking about infinite sets, and that I don't think we have a formal proof of the following statement, I think it would be fair to say that the ALL(\*) subset of CFGs is bigger than the LR subset.


## Why I write recursive descent parsers (despite their issues)
https://utcc.utoronto.ca/~cks/space/blog/programming/WhyRDParsersForMe

Today I read Laurence Tratt's [Which Parsing Approach?](https://tratt.net/laurie/blog/entries/which_parsing_approach.html) ([via](https://lobste.rs/s/9pcqys/which_parsing_approach)), which has a decent overview of how parsing computer languages (including little domain specific languages) is not quite the well solved problem we'd like it to be. As part of the article, Tratt discusses how [recursive descent parsers](https://en.wikipedia.org/wiki/Recursive_descent_parser) have a number of issues in practice and recommends using other things, such as a LR parser generator.

I have a long standing interest in parsing, I'm reasonably well aware of the annoyances of recursive descent parsers (although some of the issues Tratt raised hadn't occurred to me before now), and I've been exposed to parser generators like Yacc. Despite that, my normal approach to parsing any new little language for real is to write a recursive descent parser in whatever language I'm using, and Tratt's article is not going to change that. My choice here is for entirely pragmatic reasons, because to me recursive descent parsers generally have two significant advantages over all other real parsers.

1. The first advantage is that almost always, a recursive descent parser is the only or at least easiest form of parser you can readily create using only the language's standard library and tooling. In particular, parsing LR, LALR, and similar formal grammars generally requires you to find, select, and install a parser generator tool (or more rarely, an additional package).

2. If I was routinely working in a language that had a well respected de facto standard parser generator and lexer, and regularly building parsers for little languages for my programs, it would probably be worth mastering these tools. The time and effort required to do so would be more than paid back in the end, and I would probably have a higher quality grammar too (Tratt points out how recursive descent parsers hide ambiguity, for example).   
(I've developed a standard process for writing recursive descent parsers that makes the whole thing pretty mechanical, but that's a discussion for another entry or really a series of them.)  
PS: I can't comment about how easy it is to generate good error messages in modern parser generators,