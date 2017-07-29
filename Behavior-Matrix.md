To create expected reactions to interactions, Ava uses a behavior matrix. Which is basically a designed action or set of actions that triggers an expected reaction. To fully achieve this, a bit of psychology may be involved.

The behavior matrix is meant to serve as guide to human behavior. An action or series of actions by a users may indicate a particular situation or event which the system will explore with a resulting set system triggered actions.

For a module to key in to a set of action, even as simple as say: "Hi", a matchable argument of the said action or series of actions will be inserted in the matrix with a stemma pointing to the module and intent to handle the behavior. i.e.
```python
[3:hey] = <<environment::respondent::repetition>>
```
In the example, the trigger is saying "hey" 3 times, the environment module will call the respondent intent with an argument indicating a repetition.