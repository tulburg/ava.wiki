To create expected reactions to interactions, Ava uses a behavior matrix. Which is basically a designed action or set of actions that triggers an expected reaction. To fully achieve this, a bit of psychology may be involved.

The behavior matrix is meant to serve as a guide to human behavior. An action or series of actions by a user may indicate a particular situation or event which the system will explore with a resulting set of system triggered actions.

For any module to take advantage of this functionality, a matchable argument of the said action or series of actions will be inserted in the matrix with a stemma pointing to the module and intent to handle the behavior. i.e.
```python
[3:hey] = <<environment::respondent::repetition>>
```
In the example, the trigger is saying "hey" 3 times, the environment module will call the respondent intent with an argument indicating a repetition.

### Classes

A class is a set of events that indicates an action. e.g. an engagement class
```python
hi ->  what are you up to  ->  so how is everybody   =  <<relationship::respondent::engagement>>
```
With a bit of psychology, a series of conversations or actions will be triggered to create a more captivating experience. 