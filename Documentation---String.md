# String

A String is an **immutable**, **null-terminated** string implementation. "Modifying" methods like `trim` return a new String. A String instance is 24 bytes on 64-bit, 12 bytes on 32-bit.

It uses *small string optimization* (SSO), which is active including and below 11 bytes on 32-bit, and 23 bytes on 64-bit. This difference is due to space otherwise being wasted by the `size_t` used to store the size for `big` strings on 32-bit. This is *technically* adjustable at compile-time by changing the `MAX_ALLOC` constant in `String.h`.

The user, however, does not have to think about whether the String is being SSO'd or not - the interface takes care of this. 

Unless otherwise stated, String is guaranteed to be null-terminated.

## Construction

A String can be constructed using a variety of methods:

```cpp
(1) String()
(2) String(const char*)
(3) String(const Iterator start, const Iterator end)
(4) String(const String&)
(5) String(const StringView&)
(6) String String::format(...)
```

* **(1)** Constructs an empty String with size 0, also known as `""`.
Because of SSO this does not allocate anything and is really cheap. It is guaranteed that in this case the empty string is still null-terminated (the 0th char is `\0`).
* **(2)** Constructs a String from a `const char*`, aka. a string literal. This will also calculate the size using `strlen`.
* **(3)** Constructs a String from two iterator positions. `end` cannot be smaller than `start`, otherwise behavior is not defined. The resulting String is guaranteed to be null-terminated.
* **(4)** Copy-constructs a String. Will copy memory in the case of a non-small String.
* **(5)** Constructs a String from a StringView, copying its data. 
* **(6)** Constructs a String from a specific format. This is the most powerful way of constructing a String. See the String::format section for more information.

### `String::format()`

```cpp
template<typename... _Args>
static String String::format(_Args&&... args);
```

Constructs a String from an arbitrary amount and arrangement of printable types. This is inspired partially by Python3's `print()`.

Examples:
```cpp
String s = String::format("Hello", " World!");
// "Hello World!"

int i = 2315;
s = String::format("Address of i: ", PointerFormat(&i));
// "Address of i: 0x5642753ce320"

String name("Lion");
s = String::format("My name is ", name, '!');
// "My name is Lion!"

s = String::format("Octal of ", i, " is ", OctalFormat<int>(i));
// "Octal of 2315 is 4413"

s = String::format(PointerFormat(&i), " = ", HexFormat<int>(i));
// "0x7fff903e88e0 = 90b"

int x = 21, y = 54;
std::cout << String::format("Position: (", x, '/', y, ')') << std::endl;
// "Position: (21/54)"
```

`String::format` accepts anything that `StringBuilder::append` accepts; any primitive types, any string types (anything that defines `.c_str()` and `.size()`, for example `std::string`, `StringView`), etc.