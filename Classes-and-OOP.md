# Classes and OOP

Quick reference for object-oriented programming.

## Basic Class

```python
class Dog:
    species = "Canis familiaris"  # Class variable
    
    def __init__(self, name):
        self.name = name           # Instance variable
    
    def bark(self):
        print(f"{self.name} says woof!")
    
    def __str__(self):
        return f"Dog({self.name})"

# Usage
dog = Dog("Buddy")
dog.bark()
print(dog)
```

## Inheritance

```python
class Animal:
    def speak(self):
        raise NotImplementedError

class Dog(Animal):
    def speak(self):
        return "Woof!"

class Cat(Animal):
    def speak(self):
        return "Meow!"
```

## Properties

```python
class User:
    def __init__(self, name):
        self._name = name
    
    @property
    def name(self):
        return self._name
    
    @name.setter
    def name(self, value):
        if len(value) > 0:
            self._name = value
    
    @name.deleter
    def name(self):
        del self._name

user = User("Alice")
print(user.name)
user.name = "Bob"
```

## Static & Class Methods

```python
class Counter:
    count = 0
    
    @classmethod
    def increment(cls):
        cls.count += 1
    
    @staticmethod
    def is_positive(n):
        return n > 0

Counter.increment()
Counter.is_positive(-5)
```

</details>

---

<div style="display: flex; justify-content: space-between; margin-top: 40px;">
  <span>[← Functions](Functions)</span>
  <span>[File Operations →](File-Operations)</span>
</div>
