# Maintaining Backwards Compatibility

We guarantee backwards compatibility for our *public API*.

Types of backwards compatibility:

* Binary backwards compatibility
* Behavioral backwards compatibility
* Database schema backwards compatibility

## Binary Backwards Compatibility

### Definition

A client application that was compiled against 7.X can run with 7.Y (Y > X) without being recompiled.

### What kind of changes are binary compatible?

See https://docs.oracle.com/javase/specs/jls/se7/html/jls-13.html

### Toolbox

#### Add API functionality in a restricted context

Let's assume we want to extend the `ProcessInstance` interface, but the method makes only sense in the context
of process instantiation. When making a process instance query, that method should not be accessible. Thus, adding
the method to `ProcessInstance` is not a solution.

Our current instantiation method is:

```java
public interface RuntimeService{
  ProcessInstance startProcessInstanceByKey(String key);
}
```

Note that changing the declared return type breaks binary compatibility. That means, this is not a solution:

```java
public interface RuntimeService{
  EnhancedProcessInstance startProcessInstanceByKey(String key);
}
```

##### Solution 1: Add new a new API method

We add a new method to `RuntimeService` (or the instantiation builder), that returns our desired interface. The existing method
returning `ProcessInstance` must remain or else we break binary compatibility.

```java
public interface RuntimeService{
  ProcessInstance startProcessInstanceByKey(String key);

  EnhancedProcessInstance startProcessInstanceByKeyAndReturnMore(String key);
}
```

Advantages:

* The extra method makes users aware that it provides added functionality

Disadvantages:

* Cluttered API. Users unaware of the API's evolution may be confused by the fact that there are multiple methods to achive a goal.

##### Solution 2: Type-erasure hack

We extend the existing API method's return value and declare it to be an implementation of both `ProcessInstance` and `EnhancedProcessInstance`. See http://www.angelikalanger.com/GenericsFAQ/FAQSections/ProgrammingIdioms.html#FAQ104.

```java
public interface RuntimeService{
  <T extends ProcessInstance & EnhancedProcessInstance> T startProcessInstanceByKey(String key);
}
```

Note that the compiler erases the generic type `T` to the left-most upper bound in the list, here `ProcessInstance`. Thus, adding new interfaces this way **must**
append to the right of the list. See http://www.angelikalanger.com/GenericsFAQ/FAQSections/TechnicalDetails.html#FAQ105

Advantages:

* We remain with one method

Disadvantages:

* Writing `ExecutionEntity execution = runtimeService.startProcessInstanceByKey("foo");` would not result in a compilation error
* Since the erased type is `ProcessInstance`, IDE auto-completion tools are going to generate `ProcessInstance processInstance = runtimeService.startProcessInstanceByKey("foo");` when assigning the result to a variable
* Users may be confused by the rare syntax
* Implementing the method requires to cast to the unknown type `T`
* Apparently, the compiler does not detect a problem with for example `Job job = runtimeService.startProcessInstanceByKey("foo")` and this only fails at runtime

## Behavioral backwards compatibility

Make this guide better by filling this section!

## Database schema backwards compatibility

See https://github.com/camunda/camunda-bpm-platform/wiki/SQL-and-DDL-Management
