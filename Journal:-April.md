## Reflection
_Bullet points for later use in expository format in final essay_
* How do academics, moreover researchers, measure their sense of productivity?
* Appreciating an idea is far above merely having some cognitive understanding, and nothing replaces time and experience

## Tasks for the Month
_Insert in order of dependency_
* Write type checker in ELPI for limited type systems like the Lambda-pi system [here](https://www.andres-loeh.de/LambdaPi/LambdaPi.pdf)
* Study "Dependent Types" chapter from _Advanced Topics in Types and Programming Languages_ (Pierce et al.) also Part 6 in [introductory text](https://en.wikipedia.org/wiki/Types_and_Programming_Languages_
* Fully type check the following F* program by extending this [proof](https://github.com/FStarLang/FStar/wiki/_proof_ex) using the type checking rules of [micro-F*](https://www.fstar-lang.org/papers/mumon/metatheory/micro-fstar.txt) and [EMF*](https://www.fstar-lang.org/papers/dm4free/dm4f-sec3-emf-subject-reduction.txt).
```
val simple: x:int{x>=0} -> Tot int                                                                                                            
let rec simple n =
  if n = 0 then 1 else n + (simple (n - 1))

```
* Compare type systems in the aforementioned Pierce chapter with the rules seen in F*
* _probably beginning May & onward_ Compile subset of F* into LP 

## Technical Issues & Questions
* ELPI: Run-time context expansion and evaluation
* ELPI: type annotations with "of" predicate vs. type declaration

## Skills Developed
* OCaml and data structures
* Implementing elementary type systems in ELPI