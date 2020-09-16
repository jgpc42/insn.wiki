Since method bytecode is built from arbitrarily nested Clojure sequences, making your own application-specific API is easy.

``` clojure
(require '[insn.core :as insn])

(defn cat-str [s]
  [[:ldc s]
   [:invokevirtual String "concat" [String String]]])

(def class-data
  {:methods [{:name "toString", :desc [String]
              :emit [[:ldc ""]
                     (map cat-str ["foo," "bar," "quux"])
                     [:areturn]]}]})

(str (insn/new-instance class-data))
;; => "foo,bar,quux"
```

For more on organizing and combining bytecode snippets, see the [jmh-clojure][jmh] project (it is one of the reasons this library was written). In particular, the [jmh.instrument][instrument] namespace.

Chris Nuernberger has also written an excellent [blog post][post] that has a section detailing the use of insn as the bytecode-later in a translation of a custom AST that describes efficient N-dimensional numerical transformations.



[instrument]:  https://github.com/jgpc42/jmh-clojure/blob/master/src/jmh/instrument.clj
[jmh]:         https://github.com/jgpc42/jmh-clojure
[post]:        https://github.com/techascent/tech.datatype/blob/57988eef8e544b02f6f36a1b6f52aef3a02cb0d1/docs/dimensions-bytecode-gen.md
