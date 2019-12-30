### Edgedata class
In this class we produce an edge, the edge includes fields of:
```
   keySrc -> (int) The key of the intersection from which the edge begins.
   keyDest -> (int) The key of the intersection from which the edge end.
   weight -> (double)  weight of the edge.
   tag -> (int) helps with algorithms
   info -> (string) information about the edge. 
``` 
The main function in the class is:

- constractor accepts keySrc, keyDest, weight.
- getters and setters.