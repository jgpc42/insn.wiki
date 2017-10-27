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
