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



[instrument]:  https://github.com/jgpc42/jmh-clojure/blob/master/src/jmh/instrument.clj
[jmh]:         https://github.com/jgpc42/jmh-clojure
