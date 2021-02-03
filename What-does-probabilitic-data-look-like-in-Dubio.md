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


