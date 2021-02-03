# Introduction

We first focus on simple one-table queries that select certain rows (selection) or certain columns (projection). We then show how one properly queries multiple tables containing joins. Finally, it is shown how to compute probabilities for query results.

# Selection and projection

The main thing to understand when querying a table, is that a query result can only exist, when the row it originated from exists, Therefore, the sentences governing when a row exists also apply to the query results when we select only a subset of rows and/or columns. This boils down to always also keep the `_sentence` attribute with the query results. For example, selecting the last names of persons who have first name 'jon' should be formulated as follows.

```sql
SELECT lastname, _sentence
FROM person
WHERE firstname = 'jon';
```

producing the answer

| lastname | _sentence |
| --- | --- |
| 'smith' | Bdd(same=1 and src=2) | 
| 'smith' | Bdd(same=2) |

There is an important complication for queries with a `DISTINCT` in them. The above query will produce 'smith' twice, so we may want to use `SELECT DISTINCT`. Observe, however, that the resulting row for 'smith' exists if either row exists. In other words, we need an _or_ here. In general, for each distinct value, we need to associate it with the _or_ or all sentences that have this value. We can formulate that with a `GROUP BY` query and the special aggregate function `agg_or` which produces the _or_ of all sentences of a group.

```sql
SELECT lastname, agg_or(_sentence) AS _sentence
FROM person
WHERE firstname = 'jon'
GROUP BY lastname
```

producing the answer

| lastname | _sentence |
| --- | --- |
| 'smith' | Bdd((same=1 and src=2) or same=2) | 

# Join queries

Queries that involve more than one table are typically _join queries_: they specify a condition for which rows of the different tables belong together. Imagine we have another table 'order' containing the 'id' of the person, the 'orderid', 'orderdate','amount' of the order, and other attributes. Note that there may also exist uncertainty in the other table, so it will also have its own `_sentence` attribute. We can then query for all orderids and amounts for each person in the manner below. The connectives `&`, `|`, and `not` also exist as operators with which we can construct new sentences (Bdd values) from existing ones. Here we need `&`, because a resulting row only exists if both the person row exists as well as the order row.

```sql
SELECT order.orderid, order.amount, (order._sentence & person._sentence) AS _sentence
FROM person, order
WHERE person.id = order.id
```

The _JOIN syntax_ can also be used:

```sql
SELECT order.orderid, order.amount, (order._sentence & person._sentence) AS _sentence
FROM person JOIN order ON (person.id = order.id)
```

# Computing probabilities

A final important aspect of querying probabilistic data, is to compute probabilities with the query results:one is typically not interested in the sentences, but in the probability that the row exists. There is a `prob` function defined which requires two arguments: a value of the `dictionary` type and a value of the `Bdd` type. The dictionary is needed, because the BDD doesn't have information on probabilities; these are only stored in the dictionary. In other to provide for the dictionary, we need to join with the `_dict` table as well:

```sql
SELECT order.orderid, order.amount, prob(d.dict, order._sentence & person._sentence) AS probability
FROM person JOIN order ON (person.id = order.id), dictionary d
WHERE d.name = 'mydict'
```

