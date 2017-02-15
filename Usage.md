The only different thing you have to know about this implementation of a LinkedList is that indexes don't work from 0. They start at 1. Being that said, here's a simple guide on how it works.

You can instantiate an object from the class List using the IList interface. IList interface contains the following methods:

**1.** `boolean addIndex(E e, int i);`
* Throws an index out of bounds exception if index doesn't exist.
* Adds the element at position i of vector _(remember that indexes start at 1 instead of 0)_.

**2.** `boolean addEnd(E e);`
* Adds an element at the end of the list.

**3.** `boolean addFront(E e);`
* Adds an element at the front of the list.

**4.** `boolean add(E e);`
* Adds an element at the end of the list.

**5.** `E getElement(int i)`
* Throws an index out of bounds exception if index doesn't exist.
* Gives element at position i

**6.** `boolean removeIndex(int i)`
* Throws an index out of bounds exception if index doesn't exist.

**7.** `boolean removeEnd();`
* Removes the element at the end of the list.
    
**8.** `boolean removeFront();`
* Removes the element at the front of the list.

**9.**`boolean isEmpty();`
* Returns TRUE if the list is empty, FALSE if not.
    
**10.**`int size();`
* Returns the size of the list.
    
**11.**`String toString();`
* Accesses to the _`.toString()`_ method of the elements of the list.
