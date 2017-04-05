## Goals

* Fully type check the following F* program by extending this [proof](https://github.com/FStarLang/FStar/wiki/_proof_ex) using the type checking rules of [micro-F*](https://www.fstar-lang.org/papers/mumon/metatheory/micro-fstar.txt) and [EMF*](https://www.fstar-lang.org/papers/dm4free/dm4f-sec3-emf-subject-reduction.txt).
```
val simple: x:int{x>=0} -> Tot int                                                                                                            
let rec simple n =
  if n = 0 then 1 else n + (simple (n - 1))

```

## Technical Issues

## Skills Developed

* OCaml and its data structures
* Implementing elementary type systems in ELPI