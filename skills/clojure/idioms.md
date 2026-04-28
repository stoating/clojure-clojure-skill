# Idiomatic Clojure Patterns

## Threading Macros

Prefer `->` (thread-first) and `->>` (thread-last) over deeply nested forms.

```clojure
;; good
(-> [1 2 3]
    reverse
    (conj 4)
    prn)

;; good
(->> (range 1 10)
     (filter even?)
     (map (partial * 2)))
```

Align threading steps vertically. Omit parentheses when no extra argument is needed:

```clojure
;; good
(-> x fizz :foo first frob)

;; bad - unnecessary parens
(-> x (fizz) (:foo) (first) (frob))

;; good - parens required when passing args
(-> x
    (fizz a b)
    :foo
    first
    (frob x y))
```

Use `:else` as the catch-all in `cond`:

```clojure
(cond
  (neg? n) "negative"
  (pos? n) "positive"
  :else    "zero")
```

## `when` vs `if`

Use `when` instead of a single-branch `if` or `(if ... (do ...))`.

```clojure
;; good
(when pred
  (foo)
  (bar))

;; bad
(if pred
  (do
    (foo)
    (bar)))
```

## `if-let` and `when-let`

Use `if-let` instead of `let` + `if`; use `when-let` instead of `let` + `when`.

```clojure
;; good
(if-let [result (foo x)]
  (something-with result)
  (something-else))

;; good
(when-let [result (foo x)]
  (do-something-with result)
  (do-something-more-with result))
```

## `if-not` and `when-not`

Use `if-not` instead of `(if (not ...) ...)`. Use `when-not` instead of `(when (not ...) ...)` and also instead of `(if-not ... (do ...))`.

```clojure
;; good
(if-not pred (foo))
(when-not pred (foo) (bar))
```

## `not=`

Use `not=` instead of `(not (= ...))`.

```clojure
;; good
(not= foo bar)

;; bad
(not (= foo bar))
```

## `cond` / `condp` / `case`

Prefer `condp` when the predicate and expression don't change across branches. Prefer `case` when test expressions are compile-time constants.

```clojure
;; ok
(cond
  (= x 10) :ten
  (= x 20) :twenty
  :else    :dunno)

;; better
(condp = x
  10 :ten
  20 :twenty
  :dunno)

;; best (compile-time constants)
(case x
  10 :ten
  20 :twenty
  :dunno)
```

## Anonymous Functions

Prefer `%` over `%1` for single-param literals. Prefer `%1` when there are multiple params. Don't wrap an existing function in an anonymous function needlessly. Don't use `#()` literals for bodies with more than one form.

```clojure
;; good
(filter even? (range 1 10))

;; bad - unnecessary wrapper
(filter #(even? %) (range 1 10))

;; good - multi-param: use %1
#(Math/pow %1 %2)

;; bad - multi-form body needs fn
#(do (println %)
     (* % 2))

;; good
(fn [x]
  (println x)
  (* x 2))
```

`comp` is useful for transducer chains; prefer anonymous functions for simple one-off composition:

```clojure
;; prefer anonymous fn
(map #(str/capitalize (str/trim %)) coll)

;; comp is fine for transducer chains
(def xf (comp (filter odd?) (map inc) (take 5)))
```

## Set as Predicate

Use a set as a predicate when testing membership.

```clojure
;; good
(remove #{1} [0 1 2 3 4 5])
(count (filter #{\a \e \i \o \u} "mary had a little lamb"))

;; bad
(remove #(= % 1) [0 1 2 3 4 5])
```

## Nil Punning

Use `seq` to test whether a sequence is empty (nil punning), not `empty?`.

```clojure
;; good
(when (seq s)
  (prn (first s)))

;; bad
(when-not (empty? s)
  (prn (first s)))
```

## Utility Idioms

```clojure
;; convert seq to vector
(vec some-seq)             ; good — not (into [] some-seq)

;; increment/decrement
(inc x) (dec x)            ; not (+ x 1) or (- x 1)

;; sign checks
(pos? x) (neg? x) (zero? x)   ; not (> x 0), (< x 0), (= x 0)

;; boolean conversion
(boolean (foo bar))        ; not (if (foo bar) true false)

;; range check
(< 5 x 10)                 ; not (and (> x 5) (< x 10))

;; list construction
(list* 1 2 3 [4 5])        ; not (cons 1 (cons 2 (cons 3 [4 5])))
```

## Java Interop

Use the sugared interop forms:

```clojure
;; object creation
(java.util.ArrayList. 100)       ; not (new java.util.ArrayList 100)

;; static method
(Math/pow 2 10)                  ; not (. Math pow 2 10)

;; instance method
(.substring "hello" 1 3)         ; not (. "hello" substring 1 3)

;; static field
Integer/MAX_VALUE                 ; not (. Integer MAX_VALUE)

;; instance field
(.someField some-object)          ; not (. some-object someField)
```

## Data Structures

- Prefer keywords as hash keys — interned, fast equality, work as lookup functions.
- Use literal collection syntax (`[]`, `#{}`, `{}`) instead of constructor functions.
- Avoid index-based access (`nth`); use destructuring instead.
- Use keywords as functions to look up map values: `(:name m)` rather than `(get m :name)` or `(m :name)`.
- Avoid raw Java collections (`HashMap`, arrays) unless required for interop.
- Avoid `lists` for generic storage — use vectors.

```clojure
;; good
{:name "Bruce" :age 30}
(:name m)

;; bad
{"name" "Bruce"}
(get m :name)
(m :name)  ; susceptible to NPE
```

## Types and Records

Use the generated constructor functions, not interop syntax:

```clojure
(defrecord Foo [a b])

;; good
(->Foo 1 2)
(map->Foo {:b 4 :a 3})

;; bad
(Foo. 1 2)
```

Don't override the auto-generated `->Type` constructors. Add a separate named factory function instead:

```clojure
;; good
(defn make-foo [num]
  {:pre [(pos? num)]}
  (->Foo num))
```

## Mutation

**Refs:** wrap I/O with `io!` to guard against accidental use in transactions. Use `alter` over `ref-set`. Keep transactions small.

```clojure
;; good
(defn save-to-file [path content]
  (io! (spit path content)))

(dosync (alter r + 5))  ; not (dosync (ref-set r 5))
```

**Atoms:** prefer `swap!` over `reset!`. Never update an atom inside a `dosync` block.

```clojure
(swap! a + 5)  ; preferred over (reset! a new-val)
```

**Agents:** use `send` for CPU-bound work; use `send-off` for blocking I/O.

## Strings

Prefer `clojure.string` functions over Java interop:

```clojure
;; good
(str/upper-case "bruce")

;; bad
(.toUpperCase "bruce")
```

## Math

Prefer `clojure.math` over Java interop (available since Clojure 1.11):

```clojure
;; good
(math/pow 2 5)   ; with [clojure.math :as math]

;; acceptable
(Math/pow 2 5)
```

## Exceptions

Reuse standard Java exception types or use `ex-info` for data-carrying exceptions:

```clojure
;; good
(throw (ex-info "Invalid input" {:value x :reason :negative}))
(throw (IllegalArgumentException. "x must be positive"))
```

Use `with-open` instead of manual `try`/`finally` for resources:

```clojure
;; good
(with-open [rdr (io/reader "file.txt")]
  (slurp rdr))
```

Don't catch `Throwable` — catch specific exception or error types.

```clojure
;; good
(try (foo)
  (catch ExceptionInfo ex ...)
  (catch AssertionError t ...))

;; bad
(try (foo)
  (catch Throwable t ...))
```

## Namespace Manipulation in Source

Avoid calling `require`/`refer` as functions outside the REPL. Always use the `ns` form.

```clojure
;; good
(ns my-app.core
  (:require [clojure.string :as str]))

;; bad in source files
(require '[clojure.string :as str])
```

## Metadata

Use compact notation for boolean true flags:

```clojure
(def ^:private a 5)          ; good
(def ^{:private true} a 5)   ; verbose
```

Use `defn-` for private functions:

```clojure
(defn- private-fun [] ...)    ; good
(defn ^:private private-fun [] ...)  ; overly verbose
```

To mutate a var, use `alter-var-root` rather than redefining with `def`:

```clojure
;; good
(alter-var-root #'thing (constantly nil))

;; bad
(def thing nil)  ; redefining
```
