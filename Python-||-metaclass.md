```python
# 把所有
class TestMetaclass(type):
    def __new__(cls, name, bases, attrs):
        # cls : 當前的類別
        # name : 當前類別的名稱
        # bases : 當前類別的父類別
        # attrs : 產生instance當下的所有 '類別' 變數 與 方法
        mappings = dict()
        for k, v in attrs.items():
            ## 也可用hasattr(v, '__call__')或callable(v) 來過濾是否為function，如是function會回傳True
            if isinstance(v, <some of object type>):
                mappings[k] = v

        # 將所有類別變數移除，並用 __mappings__ 這個變數指到變數字典(ex.{'x1':'1','x2':'2'})
        # 之後在處理時，就loop __mappings__.items() 取key 跟 value
        for k in mappings.keys():
            attrs.pop(k)
        attrs['__mappings__'] = mappings 
        attrs['__table__'] = name 

        return type.__new__(cls, name, bases, attrs)

```