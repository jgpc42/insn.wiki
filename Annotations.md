Just like classes and members, annotations are simply maps. They can be specified for classes, methods, and fields. Provide the `:annotations` key with either a map or sequence of tuples. Method parameter annotations are also supported, specified by a map of parameter indexes to annotations.

``` clojure
(def anns {Deprecated true})

(def my-method
  {:flags [:public], :name "annotated_method", :desc [String :void]
   :emit [#_...] ;; omitted for brevity
   :annotations anns
   :parameter-annotations {0 anns}})
```

Annotation values are processed exactly the same way as in [Clojure][anns].



[anns]:  https://clojure.org/reference/datatypes#_java_annotation_support
