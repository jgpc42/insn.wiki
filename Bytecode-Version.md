By default, this library generates version 1.7 bytecode (the most recent supported by Clojure's ASM). Provide `:version` when visiting your class to override. Note that versions 1.6 and lower do not support all instructions, most notably `invokedynamic`.

``` clojure
(insn/visit (assoc class-data :version 1.5))
```
