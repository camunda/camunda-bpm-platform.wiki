Intro:

* This document is currently a draft of the Camunda Runtime team.
* We use it to gather ideas for best practices around unit testing
* We will then discuss this in the team and our goal is to produce a best practices document out of this

How to contribute: 

* Please add ideas below
* Add your name to a point that you submit
* Please do not edit points of other people => that's what the discussion is for :)
* It is fine to add a point that contradicts another point => that's what the discussion is for :)
* The list doesn't have to be exhaustive, especially regarding purely formal things
* Best Practices: Things that should be followed, but exceptions can be made

---

Best Practices:

* A test should include `//given`, `//when`, `//then` comments, so it is easy to see what is tested (Thorben)
* A test should not test multiple things, i.e. there can be only one `when` and `then` block (Thorben)
* A test should not make assertions in the `given` or `when` part; These things should be covered by other tests and the test remains concise and focused (Thorben)
* The `when` part only triggers the code under test; Any lookup for results goes into the `then` part (Thorben)
* Query tests should assert the results, not only the count of results (Thorben)
* If you need to scroll down to see the whole test, consider to break it down (Tassilo)
* A test should always have at least one assertion (Thorben)
* Use fluent AssertJ assertions (Tassilo)
* If possible, use JUnit 4 conventions (e.g. test rule, exception rule) (Tassilo)
* Write blackbox tests based on public API (Tassilo)
  * Avoid to write tests that relay on internal API (e.g. for preparing a certain state)
  * Avoid to test internal API
  * Each scenario that can be tested should be tested
* Writing parameterized tests can be timesaving but if not well designed, readability deteriorates quickly (Tassilo)
* A test method name should always begin with the word `should` (Thorben)
* Order of annotations to be determined? (Yana)
* Adding metrics on test coverage would help (Miklas)