# Comments, Docstrings, and Metadata

## Comment Syntax

Clojure has four levels of comment:

| Prefix | Use |
|---|---|
| `;;;;` | Section heading / major separator |
| `;;;` | Top-level comment (outside any definition) |
| `;;` | Code fragment comment — above the relevant code, aligned with it |
| `;` | Margin (inline) comment — at end of a line |

```clojure
;;;; Authentication Module

;;; The following functions handle token validation.
;;; They rely on the JWT library for signature checks.

(defn validate-token [token]
  ;; Check expiry before signature to short-circuit fast.
  (when (not-expired? token)
    (verify-signature token)))   ; throws on bad sig
```

Always put at least one space between the semicolon(s) and the comment text.

Comments longer than a word should start with a capital letter and use proper punctuation. Separate sentences with one space.

```clojure
;; This is a good comment.

;; this is a bad comment
```

Avoid superfluous comments that restate the obvious. Keep existing comments up to date — an outdated comment is worse than none.

## `#_` Reader Macro

Use `#_` to comment out a form. Prefer it over wrapping forms in `;;` comments:

```clojure
;; good
(+ foo #_(bar x) delta)

;; bad
(+ foo
   ;; (bar x)
   delta)
```

## Comment Annotations

Use these standard keywords for annotations, placed on the line immediately above the relevant code:

| Keyword | Use |
|---|---|
| `TODO` | Missing feature or functionality to add later |
| `FIXME` | Broken code that needs fixing |
| `OPTIMIZE` | Slow or inefficient code |
| `HACK` | Questionable practice that should be refactored |
| `REVIEW` | Code to verify is working as intended |

Format: keyword, colon, space, note. Tag with initials and date when helpful. Indent continuation lines to align with the first line:

```clojure
;; FIXME: This has crashed occasionally since v1.2.3. It may
;;        be related to the BarBazUtil upgrade. (xz 13-1-31)
(baz)
```

---

## Docstrings

### Prefer Docstrings Over `:doc` Metadata

When a form supports docstrings directly, use the inline form:

```clojure
;; good
(defn foo
  "This function doesn't do much."
  []
  ...)

;; bad
(defn foo
  ^{:doc "This function doesn't do much."}
  []
  ...)
```

### Place Docstring After the Function Name

Not after the argument vector — that creates an unevaluated string in the body, not a docstring.

```clojure
;; good
(defn foo
  "docstring"
  [x]
  (bar x))

;; bad - string is in the body, not attached as doc
(defn foo [x]
  "docstring"
  (bar x))
```

Exception: `defprotocol` method docstrings go after the argument vector:

```clojure
(defprotocol MyProtocol
  (foo [this x]
    "foo docstring"))
```

### First Line is a Summary Sentence

The first line should be a complete, capitalized sentence. This is what tooling displays in hover/completion.

```clojure
;; good
(defn frobnitz
  "This function does a frobnitz.
  It will do gnorwatz only under certain circumstances."
  []
  ...)

;; bad - summary runs into continuation
(defn frobnitz
  "This function does a frobnitz. It will do gnorwatz to
  achieve this, but only under certain circumstances."
  []
  ...)
```

### Document Positional Arguments

Wrap argument names in backticks:

```clojure
;; good
(defn watsitz
  "Watsitz takes a `frob` and converts it to a znoot.
  When the `frob` is negative, the znoot becomes angry."
  [frob]
  ...)
```

### Markdown in Docstrings

Tools like cljdoc render Markdown in docstrings — use it for tables, code blocks, and links:

```clojure
(defn qzuf-number
  "Computes the [Qzuf number](https://wikipedia.org/qzuf) of the `coll`.

  | key      | description          |
  |----------|----------------------|
  | `:opts`  | option map; see docs |

  Example:
  ```clojure
  (qzuf-number [1 2 3] {:finite-uni? true})
  ```"
  [coll opts]
  ...)
```

### Additional Docstring Rules

- Compose well-formed English sentences with proper capitalization and punctuation.
- Indent multi-line docstrings by two spaces.
- No leading or trailing whitespace.
- Wrap var references in backticks; use `[[var-name]]` to create a link.

---

## Common Metadata

### `:added`

Document when a public API was introduced:

```clojure
(defn ^{:added "0.5"} foo
  "Does something."
  []
  ...)
```

Use SemVer without the patch version: `"0.5"` not `"0.5.0"`.

### `:deprecated`

Mark deprecated APIs — use the version string when versioned, `true` otherwise. Combine with `:superseded-by`:

```clojure
(defn ^{:deprecated "0.5"
        :superseded-by "bar"} foo
  "Use `bar` instead."
  []
  ...)

;; unversioned
(defn ^:deprecated foo ...)
```

Don't use the docstring alone to signal deprecation.

### `:see-also`

Point to related vars or namespaces:

```clojure
(def ^{:see-also ["bar" "baz"]} foo
  "A very useful var."
  42)
```

### `:no-doc`

Exclude a namespace or var from generated API docs (recognized by Codox, cljdoc):

```clojure
(ns ^:no-doc my-library.impl
  "Internal implementation details.")

(defn ^:no-doc shared-helper [] ...)
```

### `:private`

Use `defn-` for private functions. Use `^:private` for private vars:

```clojure
(defn- private-fun [] ...)
(def ^:private private-var ...)
```

Access a private var in tests with `@#'some.ns/var`.

### Attach Metadata to the Right Thing

```clojure
;; attaches to the var
(def ^:private a {})
(meta #'a)  ;=> {:private true}

;; attaches to the value (the map), not the var
(def a ^:private {})
(meta a)  ;=> {:private true}
```
