DWT aims to make knowledge graphs more expressive and easier to use.


# Motivation
Knowledge graphs are at the core of some of our favorite systems -- for instance, Google search, Facebook, Siri and Alexa. Moreover, keeping a personal knowledge graph can be a life-altering experience, comparable to gaining a meditation habit and a personal secretary.


# Two problems
Knowledge graphs are hard to use. 

Moreover, graphs offer limited expressivity. In a graph there are nodes ("things") and edges ("relationships"). Every edge must contain exactly two nodes. Edges are not nodes, so edges cannot themselves be members of other edges. For these reasons, using a graph to represent nested expressions, or relationships with more than two members, is hard.

Most information -- in particular, most sentences with more than three words -- consists of nested relationships. Many relationships, moreover, are non-binary. Therefore a more general system, designed to work with higher-order and arbitrary-arity information, seems desirable.

# DWT is expressive
[Digraphs with Text](https://github.com/JeffreyBenjaminBrown/digraphs-with-text/) ("DWT") is an open-source knowledge graph toolkit.

DWT allows you to create nested relationships of arbitrary arity, by writing something that closely resembles ordinary English (or any other natural language). Here are some expressions DWT would understand:
```
turtles
I #like turtles
I #give turtles #to voters  // this "give-to" relationship has three members
#maybe (I #like voters)     // the "maybe' relationship has only one member
(I #like turtles) #because (turtles #are green)
```

To create expressions in a knowledge graph using DWT, all you have to do is write expressions like the above.


# DWT is easy to query
To query for all the things you like, you would enter `I #like /it`. To query for all the reasons you like Democrats, `(I #like Democrats) ##because /it`. 

DWT offers set operations. For instance, to find everything you need Bob or Mary to do by Friday, you could query, `I #need (Bob | Mary) #to (/it #by Friday)".

DWT offers sub-queries (the `/eval` keyword) and recursive queries (the `/branch` keyword) with similarly intuitive syntax. The query language, Hash, is (in under 1400 words) described [here](https://github.com/JeffreyBenjaminBrown/digraphs-with-text/blob/master/Hash/the-hash-language.md).