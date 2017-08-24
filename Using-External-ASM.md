Simply add a dependency on the ASM version you wish to use to your project, for leiningen, something like `[org.ow2.asm/asm "5.2"]`. Now just require `insn.objectweb-asm` before loading subsequent `insn` namespaces.

``` clojure
(ns my-project.core
  (:require insn.objectweb-asm
            [insn.core :as insn]))
```

Alternatively, you can define the `insn.objectweb-asm` property. For leiningen add `"-Dinsn.objectweb-asm"` to your `:jvm-opts`.
