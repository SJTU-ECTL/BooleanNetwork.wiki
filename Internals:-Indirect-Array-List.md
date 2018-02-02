Object pools are very commonly used. For various reasons, people often define their own pointer-like objects. Sometimes to hide the detailed implementation of a specific container (such as `iterators`), sometimes to support things like object pools. It is also very often that users of these functionalities need a way to traverse the actual objects, using these pointer-like objects. They wish to do this in a simple, intuitive, fast and reliable way. We here propose a set of concepts and one specific implementation that enables all these.

An `IndirectArrayList` is a list, implemented in terms of an array, storing pointer-like objects. Unlike `std::vector<>`, which directly stores the actual objects, it stores the reference to these objects. It is more general than `vector` of pointers, in that the list does **NOT** own the pointer-like objects (copying the list object does **not** copy the pointer-like objects), which is more memory efficient and faster.  It is easier to use than `std::vector<>`, because the type defines the *looking up the actual object with the pointer-like objects* as part of the type.

# General Information
- Namespace: `ECTL::Internals::IndirectArrayList`
- Related Class / Class Templates: 
    - `Locator<>` and `ConstLocator<>`, classes defining functions to access the object through the handle
    - `Generator<>` and `ConstGenerator<>`, generator classes
    - `IndirectArrayList<>` and `ConstIndirectArrayList<>`, the actual *reference set* objects.
- Related files: `ectl_internals.h` and `ectl_internals.hpp`
- Example usage: `indirect_array_list_example.cpp`

# Key Concepts

