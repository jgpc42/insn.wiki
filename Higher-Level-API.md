Since method bytecode can be built from simple Clojure sequences and/or function composition, making your own application-specific API is easy.

``` clojure
(require '[insn.core :as insn])
(import [java.io PrintStream])

(defn cat-strs [s & strs]
  (cons [:ldc s]
        (mapcat (fn [s]
                  [[:ldc s]
                   [:invokevirtual String "concat" [String String]]])
                strs)))

(.print
 (insn/new-instance
   {:methods [{:name "print", :desc [:void]
               :emit `[[:getstatic System "out" PrintStream]
                       ~@(apply cat-strs (repeatedly 3 (comp str (partial gensym \-))))
                       [:invokevirtual PrintStream "println" [String :void]]
                       [:return]]}]}))
;; => -3832-3833-3834
```
