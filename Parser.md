# Grammar
We use the same grammar as [open cypher](https://s3.amazonaws.com/artifacts.opencypher.org/Cypher.g4) but remove features that are not yet supported. See [issue#57](https://github.com/graphflowdb/graphflowdb/issues/57) for a list of features that are currently removed.

# Parser
Parser class structure closely follows open cypher grammar.
## Graph Pattern
- NodePattern: `(a:Person)`
  - name, type 
- RelPattern: `-[e1:knows]->`
  - name, label, direction
- PatternElementChain: `-[e1:knows]->(b:Student)`
  - relPattern, nodePattern 
- PatternElement: `(a:Person) -[e1:knows]->(b:Student)  -[e2]->(c) `
  -  nodePattern, vector\<PatternElementChain\>
- MatchStatement: `MATCH ..., ...`
  - vector\<PatternElement\> 
- SingleQuery `MATCH ... MATCH ...`
  - vector\<MatchStatement\>