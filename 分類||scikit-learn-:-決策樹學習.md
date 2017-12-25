## 最大化資訊增益(Information Gain , IG)
## 不純度計算方法 (越純值就越小，參閱impurity.py)
* Gini impurity
* entropy
* classifcation error
> 每一層(父節點與子節點)會計算IG值，取IG值越大越好(即子節點不純度越小越好)
> IG值算法: 父不純度 - 所有(各別子節點不純度*各別子節點樣本數/所有樣本個數)和
> 運行時，會於每一層訂一個分類標準(ex. 長度大於 n )來計算IG值，介由調整分類標準(n的大小)來找最大IG

