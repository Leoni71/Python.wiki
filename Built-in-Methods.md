# Menu
[super()](https://github.com/Leoni71/Python/wiki/Built-in-Methods#super)
## Super()
`super()` has two advantages:
* Avoid referring to the base class explicitly
```
Class Base():
   def __init__():
      print("In Base")

Class A():
   def __init__():
      print("In A")
      Base.__init__() # referring explicitly
```
In this case, we have to remember the exact name of the parent class every time. Instead, it's really nice using `super()` to refer to the parent class(es).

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