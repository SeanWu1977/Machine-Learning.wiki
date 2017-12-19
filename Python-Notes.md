### 傳回 list 中，大於10的項目。(回傳為一list, 因為[ ] 在外層。)
> `[x for x in <list> if x > 10]`



### raw string
>`r'<string>'`



### unicode string
>`u'<string>'`


### zip用法
>`zip(x,y)` <BR>
> x = [1,2,3,4] <BR>
> y = [5,6,7,8] <BR>
> zip(x,y) = [(1,5),(2,6),(3,7),(4,8)]



### python 內積 (2,3較好)
>1. `sum([x*y for i,j in zip(x,y)])` <BR>
>2. `x.dot(y)`  (import numpy as np)<BR> 
>3. `np.dot(x,y)`  (import numpy as np)<BR>


### 陣列隨機排序
> `np.random.seed(n)`  當n相同，random結果會相同 <BR>
> `r=np.random.permutation(n)` 傳回0~(n-1)隨機排序陣列 <BR>
> `RX=X[r]`  回傳依r所指定的順序陣列 <BR>


### 將多維陣列轉為1維陣列
> `x.ravel()`  

### 看陣列長像
> `x.shape`  回傳list為每一維度的長度(d1, d2, ...)