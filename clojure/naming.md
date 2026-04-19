# Naming Conventions

## Functions and Variables

Use `lisp-case` (kebab-case) for function and variable names.

```clojure
;; good
(def some-var ...)
(defn some-fun ...)

;; bad
(def someVar ...)
(defn somefun ...)
(def some_fun ...)
```

## Protocols, Records, Structs, and Types

Use `CapitalCase` (PascalCase). Keep acronyms uppercase.

```clojure
;; good
(defprotocol Serializable ...)
(defrecord HttpRequest ...)
(deftype XMLParser ...)

;; bad
(defprotocol serializable ...)
(defrecord http-request ...)
```

## Predicates

Names of predicate functions (returning boolean) end with `?`.

```clojure
;; good
(defn palindrome? ...)

;; bad
(defn palindrome-p ...)   ; Common Lisp style
(defn is-palindrome ...)  ; Java style
```

## Unsafe / Side-Effecting Functions

Functions not safe in STM transactions (side effects) end with `!`.

```clojure
;; good
(defn save-user! [user]
  (db/insert! user))

;; bad - side-effecting but no ! warning
(defn save-user [user]
  (db/insert! user))
```

## Conversion Functions

Use `->` prefix instead of `to` in conversion function names.

```clojure
;; good
(defn f->c ...)

;; not as good
(defn f-to-c ...)
```

## Dynamic Vars

Wrap dynamic vars in `*earmuffs*`.

```clojure
;; good
(def ^:dynamic *a* 10)

;; bad
(def ^:dynamic a 10)
```

## Constants

No special notation for constants — everything is assumed constant unless otherwise specified. Do not use SHOUTING_CASE or `+plus-signs+`.

```clojure
;; good
(def max-size 10)

;; bad
(def MAX-SIZE 10)    ; Java style
(def +max-size+ 10)  ; Common Lisp style
(def *max-size* 10)  ; reserved for dynamic vars
```

## Unused Bindings

Use `_` for destructuring targets and function arguments whose value will be ignored.

```clojure
;; good
(let [[a b _ c] [1 2 3 4]]
  (println a b c))

(dotimes [_ 3]
  (println "Hello!"))
```

When naming helps understanding, prefix with `_` to signal intentional non-use:

```clojure
;; better - name conveys what is being ignored
(defn myfun1 [context _user]
  (assoc context :foo "bar"))

(defn myfun2 [context {:keys [id] :as _user}]
  (assoc context :user-id id))
```

## Idiomatic Parameter Names

Follow `clojure.core` conventions:

| Name | Meaning |
|---|---|
| `f`, `g`, `h` | function input |
| `n` | integer, usually a size |
| `i`, `index` | integer index |
| `x`, `y` | numbers |
| `xs` | sequence |
| `m` | map |
| `k`, `ks` | key, keys |
| `v`, `vs` | value, values |
| `s` | string |
| `re` | regular expression |
| `sym` | symbol |
| `coll` | a collection |
| `pred` | predicate closure |
| `xf` | transducer |
| `ns` | namespace |
| `& more` | variadic input |

In macros: `expr` (expression), `body` (macro body), `binding` (binding vector).

In protocol/record methods: `this` for the first argument (the object being operated on).

## Namespace Segments

Use `lisp-case` in composite namespace segments: `bruce.project-euler`, not `bruce.projectEuler`.
