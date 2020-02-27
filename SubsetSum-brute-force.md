O(n2^n)
Example data: Set=[1,2,3,4] K=10
```java
 static boolean subsetSum(int nums[], int S) 
    {    
        int n = nums.length;   //1
        int subsetTotal;       //1
     
        for (int i = 0; i < 1<<n; i++) //1 + 2^n + 1 
        { 	subsetTotal = 0;					//1
            for (int j = 0; j < n; j++) { 		//n
                if ((i & (1 << j)) > 0) {       //n*3          	
                	subsetTotal+=nums[j];		//n*2
                }
            }            
            if(subsetTotal==S) {				//2^n
            	return true;					//1
            }
        } 
        return false;							//1
    } 
```
![](https://github.com/Davaabayar/CS435/blob/master/1.PNG)

![](https://github.com/Davaabayar/CS435/blob/master/2.PNG)