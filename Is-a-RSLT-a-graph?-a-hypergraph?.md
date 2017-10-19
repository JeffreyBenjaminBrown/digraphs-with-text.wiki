The graph is a data structure consisting of "nodes" and "edges", where each edge contains an ordered pair* of nodes. The hypergraph is a generalization of the graph in which each "hyperedge" contains, rather than an ordered pair of nodes, an unordered set of nodes. In a "labeled graph" there is information (a "label") attached to each node and|or each edge; a "labeled hypergraph" is similar.

Like a hypergraph, relationships in a RSLT can contain any number of subexpressions. Like a graph, the members of a relationship in a RSLT are ordered: "x #likes y #because z" is different from "x #likes z #because y". 

Just as edges in a graph cannot contain other edges, hyperdges in a hypergraph cannot contain other hyperedges. By contrast, relationships in a RSLT are themselves expressions, allowing the possibility that relationships belong to other members -- as in, for instance, "(x #uses y) #because (x #(cannot get) z)".

Relationships in a RSLT carry, in addition to an ordered set of members, a "template", which is like an edge label; this is what distinguishes, for instance, "x #knows y" from "x #is y". Unlike a labeled graph or hypergraph, the labels in a RSLT are first-class citizens: they are expressions, and can belong to relationships, as in "(_ #needs _) #(is equivalent to) (_ #needs _)".


* In math, the edges in a graph are unordered pairs; "directed graph" or "digraph" is the term for a graph in which the edges are ordered. In computer science, typically "graph" is interpreted to mean "digraph".