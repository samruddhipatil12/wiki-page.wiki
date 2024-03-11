# 1. What is String Buffer ? 

* In Java, a String Buffer is a class that represents a mutable sequence of characters. "Mutable" means it can be changed or modified after it is 
  created.
* Think of it like a container for holding text that you can edit. You can append (add to the end), insert, or delete characters within the String 
  Buffer.
* This is useful when you need to manipulate strings frequently because it's more efficient than using regular strings, which are immutable 
  (unchangeable). String Buffer helps avoid the overhead of creating a new string every time you modify it.

## 1.1 When we use string buffer ?

* We use StringBuffer in Java when we need to work with strings that may change frequently.
* For example, if you're building a long string by adding smaller strings together, or if you're making a lot of modifications to a string (like 
  inserting or deleting characters), String Buffer can be more efficient than regular strings because it allows you to modify the content without 
  creating new string objects each time.
* So, whenever you have dynamic string operations where you need to make frequent changes, String Buffer comes in handy.
 

# 2. What is String Builder ?

* In Java, a String Builder is another class that represents a mutable sequence of characters, just like String Buffer.
* Similar to String Buffer, it allows you to manipulate strings efficiently by appending, inserting, or deleting characters. The difference is that 
  String Builder is not synchronized, meaning it's not thread-safe. This makes String Builder faster in single-threaded applications but not suitable for 
  concurrent (multi-threaded) environments.
* So, if you're working in a single-threaded environment and need to manipulate strings dynamically, String Builder is the way to go for efficiency.

  