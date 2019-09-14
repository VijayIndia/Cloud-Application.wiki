
These are the different types of queries
i)Search query
ii)Count query

There are 2 different context(scopes)
i)Query Context -Score is taken into consideration
ii)Filter Context -Score is not taken into consideration

Query Context:

There are different types of Query Context 
i)Compound Query
ii)

Compound Query:

i)bool query -Default query for combining multiple leaf nodes
ii)boosting query  
iii)constant_score query
iv)dis_max query
v)function_score query


boolean query:
i)must-contributes to score
ii)filter -scoring is ignored
iii)should -should appear in the document
iv)must_not -shouldn't appear in the document



