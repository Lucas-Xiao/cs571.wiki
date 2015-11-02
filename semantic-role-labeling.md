```
public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID){
    List<NLPNode> arguments = new ArrayList<NLPNode>();
    NLPNode predicate = nodes[predicateID];
    for(NLPNode candidate: predicate.getDependentList()) argements.add(candidate);
    NLPNode ancestor=predicate.getHead();
    while(ancestor!=null){
         for(NLPNode candidate: ancestor.getDependentList()) if(candidate!=predicate) arguments.add(candidate);
         predicate=ancestor;
         ancestor=ancestor.getHead();
    }
    return arguments;
}
```