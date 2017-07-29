The approach of Ava to semantics is Symbols. The process is simply downing complex sentences into simple, matchable and extractible symbols. The approach parses different aspect of the sentence to actions, pointers, modifiers (negators, quantitates, conditioners, emphasizers etc.) and objects. i.e.
```python
a very very good job = [good:80][1:job]
```
In the given example, a score of 40 is assigned to the intensifier "very" and a quantitate "a" is assigned as 1.
____
### Base Words
In any primary NLP, lemmas are considered i.e. `quantity, quantitative, quantitates... = quantit`. To further advance this, base words is introduced. Beyond a lemma, there are phrases, given the right context, that can simply be traced to a parent word i.e.
```python
boogie down, getting [one's] groove on etc. = dance
```
So before considering modifiers for symbol generation, every word parsed as input will first be normalized to their base words. Each primary base words in parse context are called keywords.
____
### Dependencies
All modifiers operate on a subject or an object. To indicate this in symbols, subjects of modifiers are wrapped in brackets i.e.
```python
sorry for bordering you = [sorry]([border](self))
```
___
### Module Parsing
The first level of normalization happens at the application level. The second level takes place in each module. In semantics, context will determine the meaning of each words in the sentence. At the first level, words are generally parsed to base words and minimal modifiers are considered. But in each module, further parsing takes place that follows case-method-value approach (methods: either a substitution, an insertion, a deletion or a transposition).
___
### Object, Entities & Subjects
In any language, a sentence is either about an object, entity or a subject. In Ava's semantics, these parameters are considered under parent - **Type**. For example, memories are all saved as **event type**. There parameters are referenced in the database in the object-reference-value format. i.e.
```go
0x4 name tolu    0x4 type 0x2     0x2 name person
```
In general, few things to bear in mind: 
```python
properties - is (value - any)
entity - do (action), has (properties - objects), is (sets - parent)
sets - has (properties - objects), is (sets - parent)
types - has (properties - objects)
```

