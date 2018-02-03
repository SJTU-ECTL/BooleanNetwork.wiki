# *Referential objects* and their properties

To put it in an easy way, *referential objects are objects that behave like pointers*. Referencing objects do not store the object. It does not **OWN** the object either. It merely points-to, or references to the actual objects in question. Implicitly or explicitly, when you dereference a referential object, it gets you the actual objects. Tne very famous of examples of referential objects are `iterator`s. 

This might look confusing, but actually compared "references" in C++, pointers are much more like referencing objects. Because you can often rebind the referential objects to have them referencing another object, however not C++ references.

The counterpart of referential objects are *value typed* objects. Value typed objects are self-contained. Altough is very often that value typed objects also contains pointers internally. The biggest difference is that they own the data. One example of such differences are:

- When you copy-construct an `iterator`, you do **NOT** copy the object it refers to. However, if you copy construct the container, all objects get copied along the way. We say that `std::vector<>`s, or all STL containers are value containers, because the objects in the containers are considered part of the container's value. When the container gets copied, they also get copied. 
- It is possible to delete the object an `iterator` points to before the `iterator` itself is deleted. When you delete an iterator, the object it refers to is still there. In this sense, the iterator does not *own* the object. The lifetime of the object that iterators refer to is not tied to iterators at all. 

*Referential objects* and *value typed* have very different semantics. It is always very important to first be sure whether the object in question is a referential object or a value typed object. Usually, referential objects are small, and can be (and recommended to be) passed by value. On the other hand, valued typed objects can be very large, and copying them may take a long time. Examples of referential objects are `NodeRef` objects and `NodeSet`s. Circuits, such as `Netlist`s are always value typed objects.

# Referential objects and `const`-ness

