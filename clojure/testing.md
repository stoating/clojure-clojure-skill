# Testing Conventions

## Directory Structure

Store tests in a separate `test/` directory that mirrors `src/`:

```
src/yourproject/foo.clj
test/yourproject/foo_test.clj
```

Your build tool (deps.edn, Leiningen) should include the `test/` directory automatically from project templates.

## Namespace Naming

Test namespaces use the `-test` suffix:

```
yourproject.foo       → yourproject.foo-test
```

The file lives at `test/yourproject/foo_test.clj` (underscores in path, hyphens in namespace).

## Test Naming

Use `deftest` with a `-test` suffix on the name:

```clojure
;; good
(deftest something-test ...)

;; bad
(deftest something-tests ...)
(deftest test-something ...)
(deftest something ...)
```

## `testing` Blocks for Context

Group related assertions in `testing` blocks to clarify failure output:

```clojure
;; good
(deftest user-validation-test
  (testing "rejects blank names"
    (is (not (valid? {:name ""}))))
  (testing "accepts valid names"
    (is (valid? {:name "Bruce"}))))

;; bad - no context when an assertion fails
(deftest user-validation-test
  (is (not (valid? {:name ""})))
  (is (valid? {:name "Bruce"})))
```

## Informative Assertion Messages

Add a message to `is` when the assertion alone doesn't explain the failure:

```clojure
;; good - message explains what went wrong
(is (= 200 (:status response)) "Expected HTTP 200 for valid input")

;; ok - obvious assertion doesn't need a message
(is (true? (even? 4)))
```

## `are` for Tabular Tests

When testing the same logic with many inputs, use `are` instead of repetitive `is` forms:

```clojure
;; good
(deftest palindrome?-test
  (are [s expected] (= expected (palindrome? s))
    "racecar" true
    "hello"   false
    "madam"   true
    ""        true))

;; bad - repetitive
(deftest palindrome?-test
  (is (true?  (palindrome? "racecar")))
  (is (false? (palindrome? "hello")))
  (is (true?  (palindrome? "madam")))
  (is (true?  (palindrome? ""))))
```

## One Concept per `deftest`

Each `deftest` covers one logical behavior. Use `testing` blocks for sub-cases rather than a separate `deftest` for every edge case.

## `with-redefs` Sparingly

Use `with-redefs` only for external boundaries (HTTP, database, clock). Prefer designing functions to accept dependencies as arguments:

```clojure
;; good - inject the dependency
(defn fetch-users [http-get]
  (http-get "/api/users"))

(deftest fetch-users-test
  (is (= [{:name "Bruce"}]
         (fetch-users (constantly [{:name "Bruce"}])))))

;; ok for integration-level tests
(deftest fetch-users-integration-test
  (with-redefs [http/get (constantly {:body [{:name "Bruce"}]})]
    (is (= [{:name "Bruce"}] (fetch-users)))))
```

## Testing Expected Exceptions

Use `thrown?` and `thrown-with-msg?` to assert that code raises the expected exception:

```clojure
(deftest division-test
  (is (thrown? ArithmeticException (/ 1 0)))
  (is (thrown-with-msg? ExceptionInfo #"Invalid" (validate! nil))))
```

## `match?` for Structural Assertions

Use `match?` from [matcher-combinators](https://github.com/nubank/matcher-combinators) when testing functions that return maps with generated or dynamic fields (IDs, timestamps). It asserts on structure and types without over-specifying:

```clojure
(require '[matcher-combinators.test])

;; good - resilient to new fields, clear diffs on failure
(is (match? {:id       uuid?
             :name     "Alice"
             :status   :active
             :created-at inst?}
            (create-user! {:name "Alice"})))

;; bad - brittle, breaks when a new field is added
(is (= {:id "abc-123"
        :name "Alice"
        :status :active
        :created-at #inst "2024-01-01"}
       (create-user! {:name "Alice"})))
```

## `thrown-match?` for Exception Data

For `ex-info` exceptions, prefer `thrown-match?` over `try`/`catch` boilerplate:

```clojure
;; good
(is (thrown-match? ExceptionInfo
                   {:type :validation-error :field :email}
                   (validate! {:email "bad"})))

;; bad - verbose
(is (thrown? ExceptionInfo
       (try (validate! {:email "bad"})
            (catch ExceptionInfo e
              (is (= :validation-error (:type (ex-data e))))
              (throw e)))))
```
