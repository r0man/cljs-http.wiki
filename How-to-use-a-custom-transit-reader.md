```clojure
(defn read [href]
  (http/get
   href
   {:transit-opts
    {:decoding-opts
     {:handlers {"r" (fn [v] (goog.Uri. v))}}}}))
```