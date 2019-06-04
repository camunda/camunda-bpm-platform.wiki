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
* Indentation for those chaining lines is four spaces (Tobias)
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
* Bracket placement overall in Kernighan and Ritchie style ("Egyptian brackets") for nonempty blocks and block-like constructs (Tobias)
```java
return new MyClass() {
  @Override public void method() {
    if (condition()) {
      try {
        something();
      } catch (ProblemException e) {
        recover();
      }
    } else if (otherCondition()) {
      somethingElse();
    } else {
      lastThing();
    }
  }
};
```
* Always use a `default` branch in `switch-case` statements, MAY be omitted for switch statements on enums if ALL values are used (Tobias)
* Everyone should use the same encoding (UTF-8?) (Tobias)
* Everyone should commit the same line endings (Tobias)
* Import order: (Tobias)
    1. static imports in a single block
    2. non-static imports in a single block, divided from static imports by a blank line
* variables are declared close to its fist usage, not at the beginning of their block (Tobias)
* use the recommended order of modifiers: ```public protected private abstract default static final transient volatile synchronized native strictfp``` (Tobias)

Best Practices:
* committing guidelines: (Miklas)
  * when to use chore/feat/fix/...
  * what to use in brackets (engine/rest/engine-rest/...)
* utilize a plug-in like CheckStyle to allow the IDE to help enforce our coding style across IDEs (https://checkstyle.org/) (Chris)
* ..