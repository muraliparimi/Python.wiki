# Attributes

There are class attributes and instance attributes. While instantiating we don't need to provide value for class attributes (example: Max_Height from below class Dog). Each instance of a class can still make changes to the class attribute

```
class Dog:
    Max_Height = 6
    def __init__(self, color):
        self.color = color
```


***

# Inheritance and Composition