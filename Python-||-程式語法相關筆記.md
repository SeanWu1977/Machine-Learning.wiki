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


### Conditional expressions
> [ function(x) if x > 0 else '' for x in row ] <BR>
> 對每一筆row，當x > 0 執行function(x) 否則 回傳 ''<BR>
> 輸入長度 = 輸出長度

### list comprehensions 
> [x for x in S if x % 2 == 0] <BR>
> 對每一個 x 而言， 只有x % 2 == 0 時回傳x至list<BR>
> 輸入長度 >= 輸出長度

### 關於class變數
> 新instance之變數再還沒操作時，會參照class的預設值。<BR>
> 此時class的值變動，instance之變數就會變動。<BR>
> <BR>
> 當instance對該變數進行變動時，該變數才會與class的值脫離。<BR>
> 此時class變數怎麼改，instance變數都不會影響<BR>
> <BR>
> 用法：可對所有該class的instance同時變動該變數的值，達到統一值。<br>
> 