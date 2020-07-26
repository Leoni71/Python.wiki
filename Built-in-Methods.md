# Menu
[super()](https://github.com/Leoni71/Python/wiki/Built-in-Methods#super)
## Super([type[, object-or-type]])
`super()` has two advantages:
* Avoid referring to the base class explicitly
```
Class Base():
   def __init__():
      print("In Base")

Class A():
   def __init__():
      print("In A")
      Base.__init__(self) # referring explicitly(in Python3)
```
In the above case, we have to remember the exact name of the parent class every time and the `__init__()` function requires 1 positional argument _self_.

Using `super()` to refer to the parent class(es), instead, can avoid both of them. 

```
Class Base():
   def __init__():
      print("In Base")

Class A():
   def __init__():
      print("In A")
      super().__init__()
```
* Handle the problem comes with **multiple inheritance**

Assume the following classes with multiple inheritance
```
Class Base():
   def __init__():
      print("In Base")

Class A():
   def __init__():
      print("In A")
      Base.__init__(self)

class B(Base):
   def __init__(self):
      print("In B")
      Base.__init__(self)

class C(A, B):
   def __init__(self):
      print("In C")
      A.__init__(self)
      B.__init__(self)
 
if __name__ == "__main__":
    c = C()
```
The outputs are:

![](https://github.com/Leoni71/Python/blob/master/img/super_1.png)

The inheritance relationship here is in diamond shape. But the result is undesirable since we do not intend to call the init function in base class twice. And this is why we need `super()`.
```
Class Base():
   def __init__():
      print("In Base")

Class A():
   def __init__():
      print("In A")
      super().__init__()

class B(Base):
   def __init__(self):
       print("In B")
       super().__init__()

class C(A, B):
   def __init__(self):
       print("In C")
       super().__init__()
 
if __name__ == "__main__":
    c = C()
```
After replacing explicit reference with `super()`, we got this:

![](https://github.com/Leoni71/Python/blob/master/img/super_2.png)

Following is the explanation of how it works based on my understanding:

**For class in python, there is a method named MRO(Methods Resolution Order). It records the correct order of next parent class.**

**Every time when `super()` is called, it leads us to the next class of _object_(default current class) in the order list starting with _object or type_ instead of the relational parent class.**

Here, the order is _C -> A -> B -> Base_. The `super()` in class C calls its next class in the order, which is A. Then `super()` in A's `__init__` calls A's next class B in that order, not A's parent class(Base). The last one in B's `__init__` works the same.

If we have duplicates of `super()` in one class, it will just repeat the finding-next operation. Like this,

```
Class Base():
   def __init__():
      print("In Base")

Class A():
   def __init__():
      print("In A")
      super().__init__()
      super().__init__()

class B(Base):
   def __init__(self):
       print("In B")
       super().__init__()

class C(A, B):
   def __init__(self):
       print("In C")
       super().__init__()
 
if __name__ == "__main__":
    c = C()
```
Output:

![](https://github.com/Leoni71/Python/blob/master/img/super_3.png)