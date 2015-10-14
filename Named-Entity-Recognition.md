```java
public double getF1(NERNode[] gold, NERNode[] sys)
{
    String gold_tag, sys_tag;
    double precision,recall;
    int i, right = 0, prediction = 0, total = 0;
    
    for(i = 0; i < sys.length; i++){
        gold_tag = gold[i].getNamedEntityTag(); 
        sys_tag = sys[i].getNamedEntityTag();
        if(sys_tag != null) {
            if(sys_tag.isNamedEntityTag(gold_tag)) right++;
            prediction++;
        }
        if(gold_tag != null) total++;
    }
    precision = right / total, recall = right / prediction;
    if((precision + recall) <= 0)
       return 0;
    else return 2*d * precision * recall / (precision + recall);
}
```