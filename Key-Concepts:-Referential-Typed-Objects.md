# *Referential typed objects* and their properties

To put it in an easy way, *referential typed objects are objects that behave like pointers*. Referencing objects do not store the object. It does not **OWN** the object either. It merely points-to, or references to the actual objects in question. Implicitly or explicitly, when you dereference a referential object, it gets you the actual objects. Tne very famous of examples of referential typed objects are `iterator`s. 

This might look confusing, but actually compared "references" in C++, pointers are much more like referencing objects. Because you can often rebind the referential typed objects to have them referencing another object, however not C++ references.

The counterpart of referential typed objects are *value typed* objects. Value typed objects are self-contained. Altough is very often that value typed objects also contains pointers internally. The biggest difference is that they own the data. One example of such differences are:

- When you copy-construct an `iterator`, you do **NOT** copy the object it refers to. However, if you copy construct the container, all objects get copied along the way. We say that `std::vector<>`s, or all STL containers are value containers, because the objects in the containers are considered part of the container's value. When the container gets copied, they also get copied. 
- It is possible to delete the object an `iterator` points to before the `iterator` itself is deleted. When you delete an iterator, the object it refers to is still there. In this sense, the iterator does not *own* the object. The lifetime of the object that iterators refer to is not tied to iterators at all. 

*Referential typed objects* and *value typed objecsts* have very different semantics. It is always very important to first be sure whether the object in question is a referential object or a value typed object. Usually, referential types are small, and can be (and recommended to be) passed by value. On the other hand, valued typed objects can be very large, and copying them may take a long time. Examples of referential typed objects are `NodeRef` objects and `NodeSet`s. Circuits, such as `Netlist`s are always value typed objects.

# Referential types and `const`-ness
One of the very important features of C++ is the widely used keyword `const`. This keyword asserts immutability on variables, functions, etc. It can facilitate compiler to generate faster code. It is also very important because its immutable semantic help programmers to write correct code. It helps to catch ill-formed logic in compile time. Since correctness and expressiveness are two major concern for this library, it is especially important to take advantage of this language feature. 

Correctly treating constness with referential types are very important.

`const`ness interacts with referential types in a very subtle way. Most of C++ learners may have struggled to differentiate the semantic of `const type* ptr1`, `type* const ptr2` and `const type* const type`. A further question is what is the semantic difference of `const_iterator` and `const iterator`. 

The difference is very subtle, yet very important. Constness has a double meaning on differential objects
- Semantic 1: A referential object always refers to the same object. For example, a pointer may always point to the same memory location. However, this semantic does not prevent changing whats **inside** the memory region.
- Semantic 2: A referential object, when dereferenced, returns a `const` modified object. Using the above example, when you derefence the pointer, you get a const object, which you cannot change. Basically, it is not possible to change objected pointed to **through the pointer**. Note that this semantic does not **PREVENT** the memory region from changing, it **only prevent the memory from being changed through the pointer**.

The problem here is that, suppose type `RefT` is a referential type. In C++ `const RefT` follows semantic 1. One might argue that this is not the case for pointers. The example is that `int*` is a referential type, while `const int*` follows semantic 2. This actually results from a miss understanding. To be clear, we analyze the semantics of these two as follows:
- `int*` is a referential type, the referenced type is `int`.
- `const int*` is a referential type. However, after applying brackets, it is parsed as `(const int)*`, so the referenced type is `const int` instead of int. 
- The two referential type actually references to different types, which is different than what's in the rule. 

Since we are dealing with referential typed objects, semantic 2 is more often required than semantic 1. In this case, we actually need two separate referential types. This is the way that STL treats the issue. It provides both `iterator` and `const_iterator`. Another observation is that you can always cast an `iterator` to a `const_iterator`, but not the other way around. Similarly for `int*` and `const int*`. This makes sense in the semantic. But we need also explicitly take care of this when implementing our own referential types.

We summarize above into the following rules:
- For every referential type to be implemented, we need to implement both itself, and a reference-to-const version. 
- For the two referential types, one need to allow users to cast the reference-to-const version to the usual version. 

