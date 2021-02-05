# Introduction

Updating information on uncertainty is called _conditioning_. The typical situation is that we obtain some new evidence that certain uncertain query answers need to be true or false or that they become more or less likely. We first focus on the latter case and then on the former.

# Updating probabilities

Suppose we obtain evidence that adds to our belief that John from source 1 and Jon from source 2 are the same person to the degree that we now belief that with probability 0.9. We can update the probability of the corresponding alternative by updating the dictionary with function `upd`. Note that we need to update both alternatives: the probability that they are not the same is reduced to 0.1, because the probabilities of all alternatives of a random variable need to sum up to 1.0. The `upd` function takes a dictionary and a specification string as arguments.

```sql
UPDATE _dict 
SET dict = upd(dict, 'same=1:0.9;same=2:0.1')
WHERE name = 'mydict';
```

# Eliminating alternatives and random variables

It can happen that certain alternatives become entirely impossible, i.e., they will have probability 0. We could set the probability to 0 with the above method, but that would be wasteful: if there is no uncertainty anymore, then keeping the alternative around is not necessary. Furthermore, it can even happen that only one alternative is left with probability 1.0. In that case, the random variable is not needed anymore. We can effectuate this by deleting all or some of the alternatives from the dictionary with the `del` function. Suppose, for example, that we are now certain that the John and Jon of both sources are the same person (although we still are uncertain which name is the correct name):

```sql
UPDATE _dict
SET dict = del(dict,'same=1;same=2')
WHERE name = 'mydict'
```

Note that there may still be sentences in the database that refer to these random variables and alternatives. We also need to update them, so that they no longer refer to them. We can do that by taking the _and_ with the remaining sole alternative or by taking the _and not_ with the eliminated alternative. Since the BDD operators as well as updating rows are relatively expensive, it may be useful to only update those rows that actually contain the random variable.

**DEPRICATED**: queries below are not valid anymore; TODO: adaptation of the queries to using the `contains` and `restrict` functions.

```sql
UPDATE person
SET _sentence = _sentence & Bdd('same=1')
WHERE hasvar(_sentence,'same')
```

Now, it may happen that some rows become impossible, i.e., they are associated with the _false sentence_ `Bdd(0)`. We can easily delete them by making use of the function `isfalse`:

```sql
DELETE person
WHERE isfalse(_sentence)
```

Finally, there can still occur sentences that have the sole remaining alternative in their sentences. If the random variable has been removed from the dictionary, it is important that all references to it are removed from the sentences.

```sql
UPDATE person
SET ???
WHERE hasrva(_sentence,'same=1')
```
