# AVA
Ava is a state persistent modular multi-intent based behavioural voice assistant.

To simply put, Ava is an artificially intelligent system that aims at making human - machine interaction as humanly as possible. In the search of this quest, a unique approach to semantics, actions and speech generation is required. This Wiki gives full understanding to every concept that makes this a reality.

### Basic Concepts
- [Semantics](https://github.com/tulburg/ava/wiki/Semantics)
The approach of Ava to semantics is **Symbols**. The process is simply downing complex sentences into simple, matchable and extractible symbols. The approach parses different aspect of the sentence to actions, pointers, modifiers (negators, quantitates, conditioners, emphasizers etc.) and objects. i.e.
```python
a very very good job = [good:80][1:job]
``` 
- [Behavior Matrix](https://google.com)
To create expected reactions to interactions, Ava uses a behavior matrix. Which is basically a designed action or set of actions that triggers an expected reaction. To fully achieve this, a bit of psychology is involved.
- [Intents](https://github.com/tulburg/ava/wiki/Intents)
Every major actions in Ava is carried out by special programs called Intents. Intents a small programs that has a set of requirements and a set of actions to satisfy those requirements.
- [Modules](https://github.com/tulburg/ava/wiki/Modules)
Ava's functionalities are designed in modules. A modules consist of sets of intents, set of triggers and a matrix mapping.
- [Speech Generation](https://google.com)
Speech generation in Ava is achieved with a direct reverse of semantics as explained above. With this approach, given two parameters: `lexprof` & `clippings`, a unique and syntactically accurate phrase can be generated for any given set of symbols.
- [Memory](https://github.com/tulburg/ava/wiki/Memory)
Every event are logged as memories. Memory are generally registered under events. Memories can be recalled, used in conversations etc.

### Research & Development


### Contribution & Donation