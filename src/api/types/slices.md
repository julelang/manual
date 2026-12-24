# Slices

Slices are pure implementation of heap allocated arrays and equivalent to Jule's slices. Useable via `__jule_Slice` type.

To allocate an slice, the `__jule_Slice<Item>::make` method is useful and standard way to do this.

For example:
```cpp
int main(int argc, char *argv[]) {
    auto s = __jule_Slice<__jule_Int>::make({1, 2, 3, 4, 5});

    std::cout << s.cap() << std::endl;
    std::cout << s.len() << std::endl;

    for (auto &item : s) {
        std::cout << item << std::endl;
    }
 
    return 0;
}
```

At the example above, the `s` allocated with initializer list.

## Allocation Slices with Buffering

You can allocate slices with the `__jule_Slice<Item>::alloc` method which is equivalent to the Jule's built-in `make([]Item, len, cap)` function.

For example:
```cpp
__jule_Int len = 10;
__jule_Int cap = 20;
auto s = __jule_Slice<__jule_Int>::alloc(len, cap);
std::cout << s.cap() << std::endl;
std::cout << s.len() << std::endl;
```

::: warning
The `alloc` method will not initialize the memory.
:::