# Semantics
The approach of Ava to semantics is Symbols. The process is simply downing complex sentences into simple, matchable and extractible symbols. The approach parses different aspect of the sentence to actions, pointers, modifiers (negators, quantitates, conditioners, emphasizers etc.) and objects. i.e.
```python
a very very good job = [good:80][1:job]
```
In the given example, a score of 40 is assigned to the intensifier "very" and a quantitate "a" is assigned as 1.

### Base Words
In any primary NLP, lemmas are considered i.e. `quantity, quantitative, quantitates... = quantit`. To further advance this, base words is introduced. Beyond a lemma, there are phrases, given the right context, that can simply be traced to a parent word i.e.
```python
boogie down, getting [one's] groove on etc. = dance
```
So before considering modifiers for symbol generation, every word parsed as input will first be normalized to their base words. Each primary base words in parse context are called keywords.

### Dependencies
All modifiers operate on a subject or an object. To indicate this in symbols, subjects of modifiers are wrapped in brackets i.e.
```python
sorry for bordering you = [sorry]([border](self))
```