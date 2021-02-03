# Introduction

We first explain what probabilistic data is on a more conceptual level. Then we provide the actual representation of probabilistic data in DuBio by describing the user defined types of the DuBio extension `pgbdd`.

# Conceptual

Probabilistic data is data that is uncertain. Uncertainty in DuBio is made explicit with the use of _random variables_ that define a number of mutually exclusive _alternatives_. For example, **x** can be a random variable defining three alternatives **x=1**, **x=2**, and **x=3**. Each alternative is given a _probability_ and the probabilities for one variable need to sum up to one. For example, **x=1:0.7**, **x=2:0.2**, and **x=3:0.1**. 

Data can be made uncertain on the level of records by attaching a _sentence_ to the record that defines when it exists or not. Below you can see a table with three records specifying what a witness could have seen. In this case, witness 'amy' has seen either a blue honda, a red toyota or a green mazda. In a sense, attaching the sentence to the record makes that the record may exist in the database or is absent: it in fact specifies three possible database states, called _possible worlds_, each with a table with only one record in it.

| ID | Witness | Color | Car | _sentence_ |
| --- | --- | --- | --- | --- |
| 1 | 'amy' | 'blue' | 'honda' | **x=1** |
| 1 | 'amy' | 'red' | 'toyota' | **x=2** |
| 1 | 'amy' | 'green' | 'mazda' | **x=3** |

Complex dependencies can be established by introducing more random variables and constructing more complex sentences with **and**, **or**, and **not**. Image that we would like to integrate data from two sources, one with a person "john smith' and one with a person 'jon smith'. It is now uncertain whether or nor this is the same person. So, the resulting database state should either have one record or two. And in case it is the same person, then it is uncertain which source has the correct first name. We introduce two random variables: **same** for whether it is the same person or not, and **src** for which source is correct about the first name. We can represent this uncertain situation with the following probabilistic data representation.

| ID | Firstname | Lastname | _sentence_ |
| --- | --- | --- | --- |
| 1 | 'john' | 'smith' | **(same=1 and src=1) or same=2** | 
| 1 | 'jon' | 'smith' | **(same=1 and src=2)** | 
| 2 | 'jon' | 'smith' | **same=2** |

# DuBio representation

There are two user defined types in the `pgbdd` extension of DuBio:

- `dictionary`: this type maintains a list of all variables, its alternatives, and their probabilities. It has a constructor function accepting a string argument: a sequence of _variable_=_number_:_probability_ triples separated by semi-colons `;`. For example, `'same=1:0.8;same=2:0.2; src=1:0.6;src=2:0.4'` is an acceptable specification for the random variables, alternatives, and probabilities of the person example above.
- `Bdd`: this type represents a sentence. The "Bdd" stands for "Binary Decision Diagram" (BDD), which is a DAG representation of the truth table of a propositional formula. Equivalent sentences have the same BDD. The BDD concept makes it possible to efficiently store and manipulate the sentences. It has a constructor function accepting a string argument: a propositional formula with the _variable_=_number_ alternatives as atoms and the logical connectives `&` for _and_, `|` for or, and `not`. The sentences in the examples above are acceptable for the constructor by just replacing 'and' by `&` and 'or' by `|`.

The _dictionary_ is recommended to be stored in a table of its own, for example,

```sql
-- create the main dictionary table
CREATE TABLE _dict (name varchar(20), dict dictionary);
-- create the 'mydict' dictionary
INSERT INTO _dict(name,dict) VALUES ('mydict',dictionary(''));
```

New variables can be added by updating the dictionary, for example,

```sql
UPDATE _dict
SET dict=add(dict,'same=1:0.8;same=2:0.2; src=1:0.6;src=2:0.4')
WHERE name='mydict';
```

The sentences are recommended to be stored as an additional attribute `_sentence` in a table, for example,

```sql
DROP TABLE IF EXISTS person CASCADE;
CREATE TABLE person (
    id integer,
    firstname text,
    lastname text,
    _sentence Bdd
);
```

Actual sentences can then be inserted with the data itself, for example,

```sql
INSERT INTO person
VALUES (1,'john','smith',Bdd('(same=1 and src=1) or same=2')),
       (1,'jon','smith',Bdd('same=1 and src=2')),
       (2,'jon','smith',Bdd('same=2'));
```

# Display of DuBio values

The dictionary is displayed as a summary with statistics on how many random variables and alternatives are in it, for example,

```sql
SELECT * FROM _dict;
```

will be displayed as

| name | dict |
| --- | --- |
| mydict | [Dictionary(#vars=10, #values=23)] |

If you really want to see everything that is in the dictionary, you can use the `print` function, for example,

```sql
SELECT name, print(dict) FROM _dict;
```

will be displayed as

| name | dict |
| --- | --- |
| mydict | same=1:0.800000; same=2:0.200000; 
|        | src=1:0.600000; src=2:0.400000; |

The sentences, i.e., the BDD values, are displayed with the same strings as they are constructed, for example,

```sql
SELECT * FROM person;
```

will be displayed as

| id | firstname | lastname | _sentence |
| --- | --- | --- | --- |
| 1 | 'john' | 'smith' | Bdd((same=1 and src=1) or same=2) | 
| 1 | 'jon' | 'smith' | Bdd(same=1 and src=2) | 
| 2 | 'jon' | 'smith' | Bdd(same=2) |