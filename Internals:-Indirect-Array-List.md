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
## Handles, Pools and Locaters
The very first concept is that of `Handle`. Handles are very much like unique identifiers. They themselves does not contain any information, but they can lead you to the objects. Typical examples of handles are:

- The `FILE*` object returned by C library call `fopen()`. You almost never poke into the returned `FILE*` structure. In fact, the C standard library has no requirement on what exactly should be pointed by `FILE*`. All you do is passing this around. Here `FILE*` is like a name of the actual file or an identifier of the actual file. You can access the actual underlying file using this handle.
- The file descriptors returned by Unix system call `open()`. File descriptors are just integers. They are nothing more than integers, but by passing these integers around you can access the actual files with system calls. You don't need to know how the system maps integers to the actual files. 
- In this sense, broadly speaking all pointers are handles. By dereferencing the pointer you can access the actual object.
- A final example is `iterator`. Remember that iterator is there to mimic the behavior of pointers. 

A concept that is tightly related to handles is the concept of *pool*s. It might not be obvious, but sometimes the handle can only uniquely identifies the object *within a certain range*. This range is called a *pool*. Examples are:
- File descriptors are only valid within the process that requests them. File descriptors in one process are meaningless in another process. It could refer to the same file (for example file descriptor 2 both refer to `stderr`, which is usually the terminal), or different file, or just no file at all. In this sense, every process maintains its own pool of files, and a file descriptor(handle) only makes sense within that pool.
- `iterator`s only make sense within the objects where they are created. If you have two `std::vector<int>`s named `v1` and `v2`. Calls like `v2.remove(v1.begin())` and `v2.remove(v1.begin())` will not make any sense, although the code **WILL** actually compile. Here `v1`'s iterators (handles) are tied to `v1` (the pool), and the same for `v2`.

One final related concept is `Locator`s. Locators are functor-like objects that retrieves the function from the pool. Unlike usual functors, locator classes do not define usual member functions, or overloads `operator()`. Instead it defines a static member function `Locator<>::locate()`. This is because a well-defined locator should:

- Be stateless. With the same pool and same handle, should always retrieve the same object.
- Be fast, this allows the compiler to inline small functions. 
- For `const` modified pools, should always return `const` modified referential objects.

Locators are implemented as class templates. The user could choose either to specialize locator for a pair of `<Handle, PooL>` type. 

Locators should always return references, const references, or referential objects (see [[Key Concepts: Referential Typed Objects|Key Concepts: Referential Typed Objects]]). 

## Referential Objects
Please refer to [[Key Concepts: Referential Typed Objects|Key Concepts: Referential Typed Objects]]