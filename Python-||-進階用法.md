# Decorator
```python
# decorator 即先執行外層函數，在執行內層函數 
# my_wrap會自動執行, 因為有return my_wrap
# Star 也會執行，因為out就會呼
def ChrismasTree(func):
    def my_wrap(*args, **kwargs):
        print("pos 1 ....")
        print("pos 2 ....")
        out = func(*args, **kwargs)
        print("pos 3 ....")
        print("my name is: ", func.__name__)
    return my_wrap

@ChrismasTree
def Star(color):
    # with color do something ...
    print(color)
    return

>>> Star("red")  # Star = ChrismasTree(Star)
```

# Dispatch
```python
# 利用getattr抓取要執行的function
# 並於return時執行(只要加()就會執行，如不加則會傳會function)
class Main():	
	def a(self):
		print('run function a')	
	def b(self):
		print('run function b')	
	def error(self):
		print('run function other')	
	def dispatch(self, fun):
		_fun = getattr(self, fun, self.error)
		return _fun()


>>> a=Main()
>>> a.dispatch('asdf')
run function other
>>> a.dispatch('a')
run function a
```