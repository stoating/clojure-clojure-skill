# Source Code Layout & Organization

## Line Length

Keep lines to 80 characters where feasible. Up to 100 or 120 is acceptable for teams that agree on it. Never exceed 120.

## Indentation

Use **spaces only** — no hard tabs.

**Body forms** (def forms, special forms, macros with body params like `when`, `let`, `with-*`, `cond`, `case`): indent 2 spaces.

```clojure
;; good
(when something
  (something-else))

(with-out-str
  (println "Hello, ")
  (println "world!"))

;; bad - four spaces
(when something
    (something-else))
```

**Function/macro arguments spanning multiple lines**: vertically align with the first argument.

```clojure
;; good
(filter even?
        (range 1 10))

;; bad - two-space indent
(filter even?
  (range 1 10))
```

**When no arguments appear on the same line as the function name**: use a single space indent.

```clojure
;; good
(filter
 even?
 (range 1 10))

;; bad - two-space indent
(filter
  even?
  (range 1 10))
```

## Bindings and Map Alignment

Vertically align `let` bindings:

```clojure
;; good
(let [thing1 "some stuff"
      thing2 "other stuff"]
  (foo thing1 thing2))
```

Vertically align map keys:

```clojure
;; good
{:thing1 thing1
 :thing2 thing2}

;; bad
{:thing1 thing1
:thing2 thing2}
```

## Blank Lines

Use a **single empty line** between top-level forms. Exception: related `def`s can be grouped without blank lines between them.

```clojure
;; good
(def x ...)

(defn foo ...)

;; good - related defs grouped
(def min-rows 10)
(def max-rows 20)
(def min-cols 15)
(def max-cols 30)

;; bad - no blank line between unrelated forms
(def x ...)
(defn foo ...)

;; bad - double blank line
(def x ...)


(defn foo ...)
```

Do **not** place blank lines inside a function or macro definition. Exception: blank lines may separate long `cond` pairs.

## Trailing Parentheses

Gather trailing parentheses on the same line — no dangling `)` on its own line.

```clojure
;; good
(when something
  (something-else))

;; bad
(when something
  (something-else)
)
```

Exception: a `(comment ...)` rich comment block may close on the next line.

## Bracket Spacing

Separate text from brackets with a space; no space immediately after an opening bracket or before a closing bracket.

```clojure
;; good
(foo (bar baz) quux)

;; bad
(foo(bar baz)quux)
(foo ( bar baz ) quux)
```

## Commas in Collections

No commas between sequential collection elements:

```clojure
;; good
[1 2 3]

;; bad
[1, 2, 3]
```

Commas in map literals are optional and can improve readability:

```clojure
{:name "Bruce Wayne" :alter-ego "Batman"}           ; good
{:name "Bruce Wayne", :alter-ego "Batman"}          ; good
{:name "Bruce Wayne"                                ; good
 :alter-ego "Batman"}
```

## Other Formatting

- Use Unix-style line endings (LF).
- End every file with a newline.
- Avoid trailing whitespace.
- One file per namespace; one namespace per file.

---

## Namespace Declaration

### Naming

- **No single-segment namespaces** — use at least two segments (`example.ns`, not `example`).
- **No more than 5 segments** — avoid overly long namespace paths.
- Favor `project.module` or `organization.project.module` schemas.
- Use `lisp-case` (kebab-case) within each segment: `bruce.project-euler`.

### `ns` Form Structure

Start every namespace with a comprehensive `ns` form. Conventional order: `:refer-clojure`, `:require`, `:import`.

```clojure
(ns examples.ns
  (:refer-clojure :exclude [next replace remove])
  (:require [clojure.string :as str :refer [blank?]])
  (:import java.util.Date))
```

With many dependencies, give each its own line and sort alphabetically:

```clojure
;; better
(ns examples.ns
  (:require
   [baz.core :as baz]
   [clojure.java.shell :as sh]
   [clojure.set :as set]
   [clojure.string :as str]
   [foo.bar :as foo]))
```

### Require Preferences

Prefer `:require :as` over `:require :refer` over `:require :refer :all`. Avoid `:use` — consider it deprecated.

```clojure
;; best
(:require [clojure.zip :as zip])

;; ok when specific vars are needed
(:require [clojure.zip :refer [lefts rights]])

;; avoid
(:use clojure.zip)
```

### Idiomatic Aliases

Use the community-standard aliases for common namespaces:

| Namespace | Alias |
|---|---|
| `clojure.string` | `str` |
| `clojure.set` | `set` |
| `clojure.java.io` | `io` |
| `clojure.java.shell` | `sh` |
| `clojure.pprint` | `pp` |
| `clojure.math` | `math` |
| `clojure.walk` | `walk` |
| `clojure.edn` | `edn` |
| `clojure.zip` | `zip` |
| `clojure.spec.alpha` | `s` |
| `clojure.tools.logging` | `log` |
| `clojure.core.async` | `async` |

For other namespaces: use the last segment as alias (e.g. `[com.example.foo :as foo]`); keep enough segments to stay unique; drop redundant words like `core` or `clj` (e.g. `[clj-time.core :as time]`). Be consistent across the whole project.
