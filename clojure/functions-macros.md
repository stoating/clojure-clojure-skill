# Functions and Macros

## Function Definition Style

Optionally omit the newline between the function name and argument vector when there is no docstring:

```clojure
;; good
(defn foo
  [x]
  (bar x))

;; also good
(defn foo [x]
  (bar x))

;; bad - body on same line as arg vector with multi-line body
(defn foo
  [x] (if (predicate? x)
        (bar x)
        (baz x)))
```

Short functions can have the body on the same line as the arg vector:

```clojure
(defn foo [x] (bar x))   ; fine for simple bodies
```

For `defmethod`, place the dispatch value on the same line as the function name:

```clojure
;; good
(defmethod foo :bar [x] (baz x))

(defmethod foo :bar
  [x]
  (baz x))

;; bad
(defmethod foo
  :bar
  [x]
  (baz x))
```

## Multiple-Arity Functions

Indent each arity form vertically aligned with its parameters:

```clojure
;; good
(defn foo
  "I have two arities."
  ([x]
   (foo x 1))
  ([x y]
   (+ x y)))

;; bad - extra indentation
(defn foo
  "I have two arities."
  ([x]
    (foo x 1))
  ([x y]
    (+ x y)))
```

Sort arities from fewest to most arguments:

```clojure
;; good - easy to scan for nth arity
(defn foo
  ([x]
   (foo x 1))
  ([x y]
   (+ x y)))
```

## Function Length

Keep functions under 10 lines of code. Aim for under 5 LOC. Short functions are easier to understand, test, and compose.

## Positional Parameters

Avoid more than 3–4 positional parameters. Long positional param lists are hard to remember and easy to get wrong at the call site. Prefer a map of options.

```clojure
;; good
(defn create-user [{:keys [name email role admin?]}]
  ...)

;; bad - callers must remember exact order
(defn create-user [name email role admin?]
  ...)
```

## Pre and Post Conditions

Use pre/post conditions rather than manual validation inside the function body:

```clojure
;; good
(defn foo [x]
  {:pre [(pos? x)]}
  (bar x))

;; bad
(defn foo [x]
  (if (pos? x)
    (bar x)
    (throw (IllegalArgumentException. "x must be positive"))))
```

## Higher-Order Functions

Prefer higher-order functions (`map`, `filter`, `reduce`) over manual `loop`/`recur`:

```clojure
;; good
(map inc [1 2 3 4 5])

;; bad - manual loop for a simple transformation
(loop [xs [1 2 3 4 5] result []]
  (if (empty? xs)
    result
    (recur (rest xs) (conj result (inc (first xs))))))
```

## No `def` Inside Functions

Never define vars inside function bodies:

```clojure
;; very bad
(defn foo []
  (def x 5)
  ...)
```

## Don't Shadow `clojure.core` Names

Don't use `clojure.core` names as local bindings — it forces fully-qualified usage inside the function:

```clojure
;; bad
(defn foo [map]   ; shadows clojure.core/map
  ...)
```

---

## Macros

### Function First

Don't write a macro if a function will do. Macros cannot be passed to higher-order functions and are harder to reason about.

```clojure
;; good - plain function
(defn square [x]
  (* x x))

;; bad - macro when a function suffices
(defmacro square [x]
  `(* ~x ~x))
```

### Write Usage Before the Macro

Design the call site first, then implement the macro to support it:

```clojure
;; Step 1: desired usage
(with-retry {:retries 3 :delay 1000}
  (fetch-data url))

;; Step 2: implement the macro
(defmacro with-retry [{:keys [retries delay]} & body]
  ...)
```

### Break Complex Macros

Extract helper functions from large macros — they can be tested independently:

```clojure
;; good - helpers are testable functions
(defn- emit-constructor [name fields]
  `(defn ~(symbol (str "make-" name)) [~@fields]
     (new ~name ~@fields)))

(defmacro defentity [name & fields]
  `(do
     (defrecord ~name [~@fields])
     ~(emit-constructor name fields)))
```

### Macros as Syntactic Sugar

A macro should be thin sugar over a plain function. Keep the logic in the function so it remains composable:

```clojure
;; good - logic lives in the function
(defn perform-transaction [db-spec func]
  (let [conn (get-connection db-spec)]
    (try
      (.setAutoCommit conn false)
      (let [result (func conn)]
        (.commit conn)
        result)
      (catch Exception e
        (.rollback conn)
        (throw e))
      (finally
        (.close conn)))))

(defmacro with-transaction [binding & body]
  `(perform-transaction ~(second binding)
                        (fn [~(first binding)] ~@body)))
```

### Syntax-Quoted Forms

Use syntax-quote (`` ` ``) to build macro output — it auto-qualifies symbols and is far easier to read than `list`/`cons`:

```clojure
;; good
(defmacro when-not [test & body]
  `(when (not ~test)
     ~@body))

;; bad - manual list construction
(defmacro when-not [test & body]
  (list 'when (list 'not test)
        (cons 'do body)))
```
