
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


