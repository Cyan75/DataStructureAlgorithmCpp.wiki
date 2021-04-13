
1. ```const char* p = szBuffer;```  
//Data that p points to cannot be changed from p

2. ```char* const p = szBuffer;```  
//p cannot point to something different.  

3. ```const char* const p = szBuffer;```  
//Both of the above restrictions apply on p

> Method #2 above is most similar to a reference. A reference cannot be `null`