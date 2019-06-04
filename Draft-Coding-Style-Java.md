Intro:

* This document is currently a draft of the Camunda Runtime team.
* We use it to gather ideas for rules and best practices around coding style
* We will then discuss this in the team and our ultimate goal is to produce a checkstyle config plus best practices document out of this

How to contribute: 

* Please add ideas for the coding style below
* Add your name to a point that you submit
* Please do not edit points of other people => that's what the discussion is for :)
* It is fine to add a point that contradicts another point => that's what the discussion is for :)
* The list doesn't have to be exhaustive, especially regarding purely formal things
* Rules: Things that must always be followed
* Best Practices: Things that should be followed, but exceptions can be made

---

Rules:

* Indentation is two spaces (Thorben)
* In our "main" code base (so excluding tests, etc.), modifier `private` is not allowed for fields and methods; `protected` should be used instead (Thorben)
* Names of `static final` member variables (class fields) are uppercase with words separated by underscores ("_");  All other variable names are camel case  (Tassilo)
* Methods in a method chaining statement are on a separate line after the first method call. (Nikola)
* Methods with more than 3 parameters have their parameters listed on separate lines. (Nikola)
* Avoid constructors with more than 3 parameters; Use setters or add a static `from` method (Tassilo)
* Use `@Override` annotations (Thorben)
* Do not use `@author` tags (Thorben)
* Do not use star imports (Tassilo)
* No unused imports (Thorben)
* No warnings should be committed (Miklas)
  * Eclipse/IntelliJ settings that produce the same amount of warnings should be used
* Cyclomatic Complexity check (Miklas)
* Use highest possible syntax level (Tassilo)
  * For Java 7 this means Diamond Operator, try-with-resources, underscores in numeric literals
* Avoid interface modifiers: `public` (methods / fields), `static` (fields) & `final` (fields); These are redundant (Tassilo)
* Bracket placement: (Thorben)
```java
if (<expr>) {
  ..
}
```
* Always use a `default` branch in `switch-case` statements (Tobias)

Best Practices:
* committing guidelines:
  * when to use chore/feat/fix/...
  * what to use in brackets (engine/rest/engine-rest/...)
* utilize a plug-in like CheckStyle to allow the IDE to help enforce our coding style across IDEs (https://checkstyle.org/) (Chris)
* ..