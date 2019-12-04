# String

A String is an **immutable**, **null-terminated** string implementation. "Modifying" methods like `trim` return a new String. A String instance is 24 bytes on 64-bit, 12 bytes on 32-bit.

It uses *small string optimization* (SSO), which is active including and below 11 bytes on 32-bit, and 23 bytes on 64-bit. This difference is due to space otherwise being wasted by the `size_t` used to store the size for `big` strings on 32-bit. This is *technically* adjustable at compile-time by changing the `MAX_ALLOC` constant in `String.h`.

The user, however, does not have to think about whether the String is being SSO'd or not - the interface takes care of this. 

## Construction

A String can be constructed using a variety of methods:

#### `String::String`

```cpp
(1) String()
(2) String(const char*)
(3) String(const Iterator start, const Iterator end)
(4) String(const String&)
(5) String(const StringView&)
```

* (1) Constructs an empty String with size 0, also known as `""`.
Because of SSO this does not allocate anything and is really cheap. It is guaranteed that in this case the empty string is still null-terminated (the 0th char is `\0`).
* (2) Constructs a String from a `const char*`, aka. a string literal. This will also calculate the size using `strlen`.
* (3) Construts a String from two iterator positions. `end` cannot be smaller than `start`, otherwise behavior is not defined. The resulting String is guaranteed to be null-terminated.
