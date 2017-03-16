#### Introduction

Metabase has very strict code quality standards for the backend codebase; [open-source code has a long life](https://erikbern.com/2016/12/05/the-half-life-of-code.html) so a bit of extra polish is worth it. The guidelines below are *additional* guidelines on top of the [Clojure Style Guide](https://github.com/bbatsov/clojure-style-guide). Be sure to follow all of the guidelines in that style guide as well unless otherwise noted in this document.

#### Table of Contents

*  [Dependencies](#dependencies)
*  [Namespace Declarations](#namespace-declarations)
*  [Variable Names & Metadata](#variable-names-and-metadata)
*  [Documentation & Comments](#documentation-and-comments)
*  [Indentation](#indentation)
*  [Functions](#functions)
*  [Record Types & Protocols](#record-types-and-protocols)

#### <a name="dependencies" />Dependencies

1.  <a name="dependencies-should-have-comment" />Dependencies in `project.clj` should have a comment explaining their purpose. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#dependencies-should-have-comment)]</sup>

    **Why?** This makes maintaining the dependency list easy and helps us avoid introducing duplicate dependencies. It also helps prevent shady kittens from introducing potentially dangerous dependencies that could cause security vulnerabilities.

#### <a name="namespace-declarations" />Namespace Declarations

1.  <a name="keep-requires-ordered" />Keep namespace `:requires` ordered as follows: <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#keep-requires-ordered)]</sup>
    *  `clojure` imports
    *  3rd-party imports
    *  `metabase` imports

    `:requires` in each group should be ordered alphabetically. 

    **Why?** This makes reading and editing the `:require` declaration easier and faster for everyone involved, and prevents duplicate `:requires`.

1.  <a name="use-existing-alias-and-refer-patterns" />Follow namespace aliasing/refer patterns used elsewhere in the codebase. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#use-existing-alias-and-refer-patterns)]</sup>

    For example, `metabase.util` should **always** be required like 

    ```clojure
    (:require [metabase.util :as u])
    ```

     **Why?** If we are consistent with our namespace aliases, people won't need to refer to the namespace declaration to determine what namespace an alias is for.

1.  <a name="require-namespaces-you-use" />Make sure to `:require` any namespace whose functions you refer to, e.g. don't use `clojure.pprint/pprint` without requiring its namespace. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#require-namespaces-you-use)]</sup>

    Avoid using fully-qualified namespaces rather than an alias so it is clear the namespace has been required without needing to refer to the `ns` declaration.

    **Why?** Using an external function without requiring its namespace means it becomes implicitly dependent on some *other* namespace requiring (i.e., loading) it. If *nobody* requires `clojure.pprint`, calls like `clojure.pprint/pprint` will cause an Exception.

1.  <a name="keep-imports-ordered" />Keep namespace `:imports` ordered as follows: <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#keep-imports-ordered)]</sup>
    *  `java` imports
    *  `clojure` imports
    *  3rd-party imports
    *  `metabase` imports

    As with `:requires`, keep each group ordered alphabetically. 

    **Why?** This makes reading and editing the `:import` declaration easier and faster for everyone involved, and prevents duplicate imports.

1.  <a name="use-full-classname-for-return-tags" />Use the full classname of any class you *imported* when tagging the *output* of a public function. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#use-full-classname-for-return-tags)]</sup>


    **Why?**  Clojure will otherwise not be able to understand the tag in namespaces where the class is not imported (things will work incorrectly).

#### <a name="variable-names-and-metadata" />Variable Names & Metadata

1.  <a name="prefer-more-verbose-names" />Prefer longer, more verbose names for functions and variables; avoid abbreviations unless they are well-known and conventional in the Clojure world. `acc`, `i`, `pred`, `coll`, `n`, `s`, `k`, and `f` are examples of well-known conventions; any Clojure developer has seen them before and can tell you what they mean. Avoid unconventional abbreviations like `tbl` and unclear variable names like `xs'`. A good function or variable name should make its purpose immediately clear. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#prefer-more-verbose-names)]</sup>


    ```clojure
    ;; too cryptic
    (defn mayb+1 [n]
      (when n
        (inc n)))
    
    ;; too verbose
    (defn add-one-to-a-number-if-non-nil [n]
      (when n
        (inc n)))
    
    ;; just right
    (defn maybe-inc [n]
      (when n
        (inc n)))
    ```

    **Why?** Code is read many more times than it is written, and clearer variable names make using and tweaking your code easier for others. [Apple's Objective-C style guidelines](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/Conventions/Conventions.html#//apple_ref/doc/uid/TP40011210-CH10-SW5), while not directly applicable to Clojure code, are a good further discussion.

1.  <a name="avoid-misleading-names" />Avoid misleading variable and function names. The names of a variable or function should clearly and unambiguously describe its purpose. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#avoid-misleading-names)]</sup>

    ```clojure
    ;; bad
    (defn nil-or-maplist? [v]     ; coll would be a better variable name because it's more specific
      (or (nil? v)
          (and (sequential? v)    ; v can actually be an array, vector, list, or lazy seq
               (every? map? v)))) 
    
    ;; good
    (defn nil-or-sequence-of-maps? [coll]
      (or (nil? coll)
          (and (sequential? coll)
               (every? map? coll))))
    ```

    **Why?** Poorly-named functions are prone to being used in cases where they're inappropriate or avoided in cases when they would be suitable.

1.  <a name="pure-function-names-should-be-nouns" />Pure function names should be nouns describing the value they return. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#pure-function-names-should-be-nouns)]</sup>

    For example, a function to compute a user's age based on their birthdate should be called `age`, not `calculate-age` or `get-age`.

    **Why?** A pure function is one which can be replaced with its value without affecting the result, so the name should reflect that.

    (Recommended reading: https://stuartsierra.com/2016/01/09/how-to-name-clojure-functions)

1.  <a name="dont-repeat-namespace-alias-in-function-names" />Don't repeat the usual alias of the namespace a function belongs to in the name of a function itself. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#dont-repeat-namespace-alias-in-function-names)]</sup>

    ```clojure
    (ns metabase.config)

    ;; bad
    (defn config-is-dev? [] ...)

    ;; good
    (defn is-dev? [] ...)
    ```

    **Why?** It's obvious that `is-dev?` in the example above is referring to dev, because it's in the `config` namespace. It's also needlessly noisy when using the function in another namespace:

    ```clojure
    ;; bad
    (when (config/config-is-dev?)
      ...)

    ;; good
    (when (config/is-dev?)
      ...)
    ```

    In some cases, following this rule will require you to use a `(:refer-clojure :exclude [...])` form in your namespace declaration. This is acceptable, and should be taken as a sign that you're following this rule correctly.

1.  <a name="capitalize-variable-names-in-docstrs" />Capitalize the names of input variables to functions in their docstrings. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#capitalize-variable-names-in-docstrs)]</sup>

    ```clojure
    ;; ok
    (defn my-inc
      "Increment `x`."
      [x]
      (inc c))
    
    ;; preferable
    (defn my-inc
      "Increment X."
      [x]
      (inc c))
    ```

    **Why?** This is the convention in other Lisp dialects, such as Emacs Lisp, and makes it easier to spot discussion of a function's input, and differentiate it from discussion of external variables, which would also end up in backticks. Also, [Cam Saül](https://github.com/camsaul) has Emacs setup to nicely highlight variables in docstrings.

    ![screen shot 2016-06-08 at 6 53 39 pm](https://cloud.githubusercontent.com/assets/1455846/15916755/b94bc85e-2daa-11e6-8c90-94dbd020209a.png)

1.  <a name="make-things-private" />Make everything `^:private` unless it is used elsewhere. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#make-things-private)]</sup>

    **Why?** It's much easier to read and refactor code when you know its scope is limited to the current namespace.

1.  <a name="make-things-const" />Make things `^:const` whenever possible. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#make-things-const)]</sup>

    **Why?** The compiler can inline constants, improving performance; it also reinforces the purpose of a variable.

1.  <a name="tag-variables-with-arglists" />Tag variables with `:arglists` metadata if they are functions but wouldn't otherwise have it, such as when using `def` to define `partial` functions or function compositions. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#tag-variables-with-arglists)]</sup> e.g.

    ```clojure
    (def ^{:arglists '([n])} plus-one (partial + 1))
    ```

     **Why?**  Good editors use this metadata show the expected arguments to a function as you're writing code.

1.  <a name="try-to-avoid-using-declare" />Try to organize namespaces in such a way that you don't need to use `declare`. This usually means putting the public portion of a namespace near the end of a file. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#try-to-avoid-using-declare)]</sup>

    **Why?** Avoiding `declare` when unnecessary forces us to read and write code in a consistent manner, that is, from top to bottom. When code is written in this consistent order we can safely assume referenced functions sit somewhere above their reference in the namespace; this makes the code easier to navigate.

#### <a name="documentation-and-comments" />Documentation & Comments

1.  <a name="public-vars-must-have-a-useful-docstring" />Every public var in Metabase must have a *useful* docstring. A useful docstring should clearly explain the purpose of the function, its inputs and outputs, and anything else that is otherwise not immediately clear. If there are other functions that have similar purposes, explain how the use-cases for this function differ. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#public-vars-must-have-a-useful-docstring)]</sup>
    
    **Why?** Code is read many more times than it is written, and a potential contributor (or even yourself in the future) won't necessarily understand the purpose of it, even if it seems clear to you when you wrote it. **Aim to keep the barrier to entry for a potential contributor as low as possible.** It saves time to have a good docstring describing the behavior of a function so someone doesn't need to jump to its implementation to work out how it behaves; it will make debugging or tweaking it easier in the future.

1.  <a name="format-docstrings-according-to-markdown" />Format docstrings according to [Markdown](http://daringfireball.net/projects/markdown/) conventions. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#format-docstrings-according-to-markdown)]</sup>
        
    **Why?** Our documentation is meant to be used with [marginalia](http://gdeer81.github.io/marginalia/) or the [Instant Clojure Cheatsheet](https://github.com/camsaul/lein-instant-cheatsheet).

1.  <a name="judiciously-use-comments" />Judiciously use comments to explain sections of code that would not immediately be clear to someone else. Avoid comments that do little more than repeat what the code already says. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#judiciously-use-comments)]</sup>

    **Why?** It's easier to tweak and understand code that has clear explanations about its purpose.

1.  <a name="make-sure-to-update-comments" />Make sure to update comments and docstrings when you change the code they describe. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#make-sure-to-update-comments)]</sup>

   **Why?** Comments and docstrings are only useful if they're up-to-date.

1.  <a name="comment-semicolon-conventions" />Comments that are on a line by themselves should start with two semicolons, unless they denote a new section of code, in which case they should start with three; comments on the same line as code should start with a single semicolon. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#comment-semicolon-conventions)]</sup>

    ```clojure
    ;;; UTIL FUNCTIONS
    
    ;; TODO - this is a preposterous function
    (defn call-twice [f x]
      (f (f x))) ; should we make this configurable somehow?
    ```

    **Why?** It's Lisp convention.


#### <a name="functions" />Functions

1.  <a name="break-up-larger-functions" />Break up larger functions (> 10 lines) whenever possible. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#break-up-larger-functions)]</sup>

    **Why?** Small functions are much easier to test, understand, and tweak.

1.  <a name="add-type-tags-when-appropriate" />Don't hesitate to add type tags to functions when it improves clarity. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#add-type-tags-when-appropriate)]</sup> 

    ```clojure
    ;; acceptable
    (defn format-date [date]
      ...)
    
    ;; better
    (defn format-date ^String [^java.util.Date date]
      ...)
    ```

    **Why?** Even if it's not preventing a reflection warning, it may help people using the function understand the expected inputs and what it will return.

1.  <a name="use-preconditions-and-assertions" />Use `:pre` and `:post` conditions to check input and output of functions (and `assert` inside functions) when useful. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#use-preconditions-and-assertions)]</sup> 

    To avoid code clutter, it is acceptable to put multiple *small* statements on the same line, e.g.

    ```clojure
    (defn my-function [x]
      {:pre [(string? x) (seq x)]}
      ...)
    ``` 

    **Why?** Assertions help keep people from "shooting themselves in the foot" and using code in a way it wasn't meant to be used. They help catch bugs faster and speed up development.

1.  <a name="prefer-higher-level-looping-constructs" />*Prefer* higher-level looping constructs like `for` over lower-level functions like `map` and `filter`. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#prefer-higher-level-looping-constructs)]</sup>

    ```clojure
    ;; acceptable
    (->> [:a :b nil :c]
         (filter #(or (keyword? x) (string? x))
         (map name)
         (map s/upper-case))
    
    ;; better
    (for [k     [:a :b nil :c]
          :when (or (keyword? k)
                    (string? k))]
      (s/upper-case (name k)))
    ```

    **Why?** `for` is usually clearer than a long chain of lower-level functions grouped together with the `->>` macro; this is especially true when `filter` would require a one-off `fn` (with `for`, you can name variables, making things clearer).

1.  <a name="write-util-functions-to-a-higher-standard" />Functions in `metabase.util` should be written to a higher standard. They should be as general as possible and be well-tested, and be *especially* well-documented. In general, they should be ones that wouldn't be out-of-place in a library like [`medley`](https://github.com/weavejester/medley). <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#write-util-functions-to-a-higher-standard)]</sup>

    **Why?** `metabase.util` is used almost everywhere so it's prudent to avoid cluttering it with functions that aren't generally useful. Since so much other code depends on it, it's also prudent to make sure the functions are well-documented and work exactly as described. 

#### <a name="indentation" />Indentation

1.  <a name="align-map-values" />Align multiline maps so values are in the same column. Use commas to separate key/value pairs in single-line maps, but not in multiline maps. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#align-map-values)]</sup>

    ```clojure
    ;; good
    {:a   100
     :bcd 200}
    
    ;; bad
    {:a 100
     :bcd 200}

    ;; good
    {:a 100, :bcd 200}

    ;; bad
    {:a 100 :bcd 200}
    ```

    **Why?** This makes reading maps faster, and looks much nicer. Remember, code is read many more times than it is written.   


1.  <a name="align-let-values" />Align values in `let` declarations or `for` constructs. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#align-let-values)]</sup>


    ```clojure
    ;; good
    (let [a   100
          bcd 200]
      ...)
    
    ;; bad
    (let [a 100
          bcd 200]
      ...)
    ```
    
    **Why?** This makes them easier to read and is much nicer to look at.

1.  <a name="align-single-line-vars" />Align the values in consecutive single-line var declarations. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#align-single-line-vars)]</sup>


    ```clojure
    ;; good
    (def ^:private ^:const outer-clause            #"\[\[.*?\]\]")
    (def ^:private ^:const outer-clause-prefix     #"^\[\[(.*?)\s.*\]\]$")
    (def ^:private ^:const incomplete-outer-clause #"\[\[.*?\{\{.*?\}\}.*?\]\]")
    
    ;; bad
    (def ^:private ^:const outer-clause #"\[\[.*?\]\]")
    (def ^:private ^:const outer-clause-prefix #"^\[\[(.*?)\s.*\]\]$")
    (def ^:private ^:const incomplete-outer-clause #"\[\[.*?\{\{.*?\}\}.*?\]\]")
    ```

    **Why?** This enhances readability and is nicer to look at.

#### <a name="record-types-and-protocols" />Record Types & Protocols

1.  <a name="protocols-should-start-with-i" />Protocol names should be camel-case and start with `I`. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#protocols-should-start-with-i)]</sup>

    **Why?** This is a fairly standard convention in the OO-world and enhances readability.

1.  <a name="define-defaults-mixins" />Define default implementations of methods of a protocol in a defaults mixin in the same namespace as the protocol declaration. The defaults mixin should be named something like `<Protocol>DefaultsMixin`. Mention in docstrings which methods have default implementations. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#define-defaults-mixins)]</sup>

    ```clojure
    (defn IIncrement
      (number-value ^Number [this]
        "Return the value of THIS as a number.")
      (increment ^Number [this]
        "Increment this value. (This is optional; the default implementation calls `inc`.)"))
    
    (def IIncrementDefaultsMixin
      "Default implementations of methods in `IIncrement`."
      {:increment inc})
    ```

    **Why?** Defaults mixins allow new methods to be added to protocol declarations without having to change every class that implements the protocol.

1.  <a name="use-strict-extend" />Use `u/strict-extend` to extend protocols, rather than `extend` and its variations or extending it directly in a `defrecord` declaration. `merge` your implementation map with any provided defaults mixins. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#use-strict-extend)]</sup>

    ```clojure
    (u/strict-extend Number
      IIncrement
      (merge IIncrementDefaultsMixin
             {:number-value identity}))
    ```

    **Why?** `u/strict-extend` catches errors in implementation maps at compile time rather than run time.
 
1.  <a name="avoid-reflection-warnings" />Don't write any code causes reflection warnings. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#avoid-reflection-warnings)]</sup>

    In your REPL, check for them by calling 

    ```clojure
    (set! *warn-on-reflection* true)
    ``` 

     **Why?** Reflection causes performance issues, and fixing it is an easy win.


1.  <a name="use-drop-first-arg" />Use `u/drop-first-arg` when appropriate for functions in implementation maps. <sup>[[link](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide#use-drop-first-arg)]</sup>


    **Why?** This lets you define functions that don't have useless a `_` placeholder arg for `this`, making them easier to test, use outside of a method context, or call in the REPL.