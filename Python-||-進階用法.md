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
# 傳入參數用**kwargs 或 *args

class Main():
	
	def a(self, *args):
		str = 'run function a '
		if len(args) > 0 :
			str += args[0]
		print(str)
	
	def b(self, *args):
		print('run function b' + args[0])
	
	def error(self, *args):
		print('run function other')
	
	def dispatch(self, fun, *args):
		_fun = getattr(self, fun, self.error)
		return _fun(*args)


>>> a=Main()
>>> a.dispatch('asdf')
run function other
>>> a.dispatch('a')
run function a
>>> a.dispatch('a', 'sean')
run function a sean
```