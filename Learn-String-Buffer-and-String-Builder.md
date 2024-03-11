# 1. What is String Buffer ? 

* In Java, a String Buffer is a class that represents a mutable sequence of characters. "Mutable" means it can be changed or modified after it is 
  created.
* Think of it like a container for holding text that you can edit. You can append (add to the end), insert, or delete characters within the String 
  Buffer.
* This is useful when you need to manipulate strings frequently because it's more efficient than using regular strings, which are immutable 
  (unchangeable). String Buffer helps avoid the overhead of creating a new string every time you modify it.

## 1.1 When we use string buffer ?

* We use String Buffer in Java when we need to work with strings that may change frequently.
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

## 2.1 When we use string builder ?

* We use StringBuilder in Java when we want to manipulate strings in a single-threaded environment and need better performance.
* For instance, if you're creating or modifying strings frequently but don't need to worry about multiple threads accessing the same data simultaneously, 
  String Builder is a good choice. It's faster than String Buffer because it's not synchronized, meaning it's optimized for speed rather than thread 
  safety.
* So, whenever you have string operations in a single-threaded program and performance is critical, String Builder is the way to go.

### Threaded Environment :
* A threaded environment, also known as a multi-threaded environment, refers to a situation where a computer program consists of multiple threads of 
  execution that run concurrently.
* A thread is a sequence of instructions that can be scheduled and executed independently by the operating system. In a threaded environment, multiple 
  threads can execute simultaneously, allowing the program to perform multiple tasks concurrently.
* Threaded environments are common in modern computer systems, especially in applications that require handling multiple tasks simultaneously or 
  efficiently utilizing multi-core processors. Examples include web servers, database systems, video games, and multimedia applications.

# 3. What are available methods for string buffer and string builder ? 

1. append(String str): Adds the specified string to the end of the current string.
1. insert(int offset, String str): Inserts the specified string at the specified position within the current string.
1. delete(int start, int end): Removes the characters from the string between the specified start and end indices.
1. deleteCharAt(int index): Removes the character at the specified position in the string.
1. replace(int start, int end, String str): Replaces the characters in the string between the specified start and end indices with the specified string.
1. substring(int start): Returns a new string that is a substring of the current string, starting from the specified index.
1. substring(int start, int end): Returns a new string that is a substring of the current string, starting from the specified start index and ending at 
   the specified end index.
1. length(): Returns the length (number of characters) of the current string.
1. charAt(int index): Returns the character at the specified index in the current string.
1. indexOf(String str): Returns the index within the current string of the first occurrence of the specified substring.

 

  