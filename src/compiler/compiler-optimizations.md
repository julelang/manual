# Compiler Optimizations

Compiler optimizations are optimizations for improving the generated object code.
The way the code you write works may change depending on the optimizations, but the result you will get will remain the same.

These changes are promised to provide gains in various aspects (e.g., runtime performance).

Compiler optimizations are turned off by default.
Optimizations are enabled with options in the build command.

::: info
Some optimizations (including production compilation) may affect numerical computation results. For example, floating-point arithmetic results may differ at different optimization levels due to optimized FMA expressions, etc. For numerical algorithms, it is recommended that tests be written for specific optimizations. Otherwise, tests with different optimizations may fail.
:::

## What an Optimization May and May Not Do

An optimization may only change speed and code size. It must not change what your program does.
This includes the panics your program raises: an optimized build panics at the same point, with the same message, as the unoptimized build.

- Every operand of an expression is still evaluated, in the same order and the same number of times.
- A safety check (bounds check, nil check, type assertion check) is removed only if the compiler can prove that it can never fail on any execution path that reaches it. If it cannot prove this, the check stays.
- Optimizations never rewrite arithmetic or boolean expressions with algebraic identities such as `x * 1`, `x - x`, `x == x` or `x && false`. These are not valid in general (NaN, signed zero, overflow, panicking or side-effecting operands) and the backend compiler already handles the valid cases.

::: info
Some flags exist only for compatibility. Their optimizations were removed because they could not be made fully safe or gave no benefit over the backend compiler. These flags are still accepted by the compiler and are still part of `--opt L1` and `--opt L2`, but they do nothing. They are listed in [Compatibility Flags](#compatibility-flags-no-op).
:::

## Always Enabled Optimizations

Some optimizations may be enabled by default and it may not be possible to disable them. These optimizations are mostly things that will not affect you if they are turned on even when you want to turn off all optimizations for your debugging.

**List of Always Enabled Optimizations**
- [Comptime Evaluation](/comptime/comptime-evaluation)

## Optimization Options

::: info
Some optimizations may not be applied for some scopes and expressions.
:::

`--opt-zcopy` \
Enabled special optimizations for the built-in copy function.
- If the source slice is an array slicing, it avoids allocating a new slice by making the slicing mutable. This only applies to the last sliced ​​array of expression.

---

`--opt-zappend` \
Enabled special optimizations for the built-in append function.

- If the element slice is an array slicing, it avoids allocating a new slice by making the slicing mutable. This only applies to the last sliced ​​array of expression.

---

`--opt-copy` \
Enables special optimizations for copy operations.\
It reduces copying operations whenever possible.

- Once proven safe, it reduces the cost of copying in range iterations. Having immutability is very effective to have this optimization.
- Refers to data instead of copying when using lvalue in match statements.

---

`--opt-deadcode` \
Enables special optimizations for dead code.\
It eliminates dead (unused / unreachable) codes from object code.

- Eliminates dead globals. A global is removed only if it has no initializer or its initializer is a constant. A global with a non-constant initializer is always kept, because its initializer runs at start-up and may have side effects.
- Eliminates dead functions.
- Eliminates dead structures (including strict type alias structures). <div class="warning-badge">experimental</div>
- Eliminates dead methods of living structures. <div class="warning-badge">experimental</div>
- Eliminates dead traits. <div class="warning-badge">experimental</div>
- Eliminates followed statements of the return statement.
- Eliminates followed statements of the empty select statement.
- Eliminates followed statements of the goto statement if possible.
- Eliminates followed statements of the built-in `panic`, and `error` function calls.

---

`--opt-len` \
Enables special optimizations for built-in `len` function.

- Simplifies expressions such as `len([]byte(myStr))` to `len(myStr)`.
- Converts expressions such as `len([]rune(myStr))` to more efficient variant which is avoids making allocation.

---

`--opt-access` \
Enables special optimizations for memory accessing.

- Skips safety checks such as boundary checking if accessed to array via constant index expression.
- Removes the cost of boundary checking of expressions like `array[i&(len(array)-1)]` for arrays whose length is power of two.
- Removes the cost of boundary checking of an indexing expression if the compiler can prove that the index is within the bounds on every execution path (bounds check elimination). <div class="warning-badge">experimental</div>
  - Works for arrays, slices and strings. Typical proven cases: loops such as `for i := 0; i < len(s); i++`, range iterations, indexes guarded by a comparison with `len`, constant offsets such as `s[i+1]` under `i+1 < len(s)`, and indexes masked or reduced with `&`, `%`, `>>`.
  - The analysis follows the control flow of the function (conditions, loops, early returns, `break` and `continue`) and keeps track of integer ranges, relations between values and the lengths of local slices and strings. It takes integer width and signedness into account, so wrap-around of integer arithmetic is never assumed away.
  - A length or index loaded from memory (struct field, pointer target, global, map value, parameter of unknown length) is trusted only until the next operation that may modify memory, such as a function call, a closure call, a write through a pointer, or `unsafe` code. After that point the check stays.
  - Only indexing is optimized. The bounds checks of slicing expressions (`s[a:b]`) are always kept.
- If it can be understood that the smart pointer or reference pointer is not nil, it removes the cost of nil dereferencing. This part is only active if `--opt-ptr` is enabled as well. See `--opt-ptr`. <div class="warning-badge">experimental</div>

::: info
If a function contains a `defer` statement, the compiler is conservative with it: the deferred code runs when the scope containing it ends, so facts that were true before it are not trusted afterwards. For nil checks the function is not analyzed at all, so its nil checks stay. In bounds checking the deferred code itself is not analyzed, and the checks that depend on state it may change stay.
:::

---

`--opt-inline` \
Enables special optimizations for inlining.

- The IR is generated includes encourage inline optimizations of the backend compiler.

---

`--opt-ptr` \
Enables special optimizations for pointers.

- Simplifies immediate pointer dereferencings. For example, if the address of the variable `x` is accessed immediately after its pointer is obtained, it directly simplifies it to `x`. This optimization can be useful in eliminating the cost of expressions used to break immutability with Unsafe Jule.
- Together with `--opt-access`: removes the nil check of a smart pointer or reference pointer dereference if the compiler can prove that the pointer is not nil on every execution path (nil check elimination). <div class="warning-badge">experimental</div>
  - Smart pointers: `p.field`, `*p`, receivers, and fields reached through them. The proof comes from allocation (`new(T)`, `&T{...}`), from conditions such as `if p != nil`, or from an earlier successful dereference of the same pointer with nothing that could have changed it in between.
  - Reference pointers (`&p: *T`, including the `*self` receiver): the proof comes from the initializer (for example `mut &p := &x` is known to be non-nil), from conditions, and from earlier successful dereferences. An assignment such as `p = nil` is tracked. A reference pointer whose address is taken with `&p` stays optimizable until something that may write through that address happens: a function call, `unsafe` code, a write through a pointer or a captured variable. At that point the old fact is dropped and the next dereference keeps its check.
  - A fact is dropped by anything that may modify the pointer: assignment, a function call, `unsafe` code, a write through another pointer, or capturing the variable in a closure. Variables passed by mutable reference or whose address is stored somewhere the compiler cannot follow are not analyzed.
  - Nil checks in functions that contain `defer` are never removed.
  - Method calls on a `&T` receiver and nil checks of function values, trait values, maps and channels are not affected.

---

`--opt-string` \
Enables special optimizations for string operations.

- Converts string comparison with empty literal to `len(s) == 0` check.
- Avoids making literal wrapper for strings when strings compared with literals.
- Erases relevant ranges of string's itself instead of making allocation for substring and assignment if string gets assignment with substring from itself. Map elements are excluded.
- Optimizes allocations of the string concatenations if possible. A chain of `+` allocates once.
- Optimizes string and bytes conversions of binary expressions such as `string([]byte) == string([]byte)`. The bytes are used as a view only when nothing can change them before the comparison ends.

---

`--opt-slice` \
Enables special optimizations for slice operations.

- Erases relevant ranges of slice's itself instead of making allocation for subslice and assignment if slice gets assignment with subslice from itself. Map elements are excluded.

---

`--opt-fallible`\
Enables special optimizations for fallible functions.

- Removes the error handling cost and forwards the return data directly when a fallible function calls another fallible function in its return statement and forwards error.
- Removes the error handling cost and forwards the error data directly when a fallible function calls another fallible function and forwards error. Since the relevant statements are not returns statements, this optimization only applied for the last statements of function algorithm.

---

`--opt-iter`\
Enables special optimizations for iterations.

- Removes casting if non-constant string casted to byte slice for range iteration. Uses string's bytes directly.
- Removes casting if non-constant string casted to rune slice for range iteration. Avoids making allocation for temporary rune slice, iterates runes of string directly.
- Makes array the slice literal expressions of the range iterations.

---

`--opt-dynamic`\
Enables special optimizations for dynamic programming features.

- If it can be proven that a type assertion `x.(T)` always succeeds, it removes the cost of not-nil and type compatibility checking of that assertion. <div class="warning-badge">experimental</div>
  - The proof is based on the control flow of the function: the interface value must have been created from exactly the asserted type on every path that reaches the assertion (for example `a := any(5); a.(int)`, or a branch where every path assigns an `int`).
  - Only plain local variables of interface type (`any`, type enums, traits) that nobody else can reach are tracked. If the variable is captured by a closure, its address is taken, it is the receiver of a method call, a field, a global, a parameter, a `range` variable or a value loaded from memory or returned by a call, the check stays.
  - Conditions are not used as evidence: `x != nil` and `match type` do not make a later assertion provable. In branches and loops a fact survives only if every path that reaches the assertion carries the same fact.
  - The operand is still evaluated exactly once, and an assertion that can fail still panics with the same message and location. The two-value form `v, ok := x.(T)` and `match type` never panic and are not affected.
  - Assertions inside deferred scopes keep their checks.

---

`--opt-std-strings`\
Enables special optimizations for the `std/strings` package.

- Removes error handling cost if possible of the `Write`, `WriteByte`, `WriteRune`, and `WriteStr` methods of the `Builder` struct.

## Optimization Levels

It can be a hassle to pass all flags one by one to send most optimizations to the compiler.
To make this easier, compiler optimization levels have been created where you don't have to pass additional flags in most cases.
These optimization levels are flag packages that activate various optimizations.

Here is the option for using optimization level:

`--opt <level>` \
Set optimization level to `<level>`.

The optimization levels are as follows:

- `L0`: The default optimization level: no special optimizations.
- `L1`: passes all `L0` flags with `--opt-zcopy`, `--opt-zappend`, `--opt-copy`, `--opt-deadcode`, `--opt-access`, `--opt-inline`, `--opt-ptr`, `--opt-string`, `--opt-slice`, `--opt-iter`, `--opt-dynamic`, `--opt-len`
- `L2`: passes all `L1` flags with `--opt-std-strings`

## Production Compilation

Production compilation is a compiler feature that must be enabled separately using the `-p` or `--production` flag. It behaves differently from optimization options, which are enabled with `--opt` options.

Production compilation may have an impact on IR rendering, but in addition, it has an impact on backend compilers. By default, your compiler compiles code to make it suitable for debugging and testing. This allows you to get faster compile times and a better debugging experience. In the common scenario for Production, you only do one build when you are sure everything is ready. That's why production builds are rarer and not the default option.

When you enable production compilation, it provides improvements that optimization options cannot provide. It can cause some changes to the IR and additionally prompts your backend compiler to compile the IR code more efficiently. In this way, significantly faster programs can be obtained by using optimization options and production compilation together.

Production compilation also normalizes information to make ready-to-production. This information is embedded, which is added to the executable file for debugging reasons with minimum cost, such as path information of panic calls, etc. Normally, the path information is an absolute path, but in production compilation, absolute paths can be ambiguous and complex to read. To prevent this, production compilation removes the prefix of the absolute path and leaves just the necessary root directory and the following path. For example, if a panic call is raised from the standard library, the path starts with `std/`; if a panic call is raised from the main package, the paths start with `mainPackageDirectory/`.

Pros of enabling production compilation:
- Disable assertions of backend compiler.
- Use maximum optimization level of backend compiler.
- Additional optimizations that vary by backend compiler.
- Do not use frame pointer if possible.
- Remove debug information overhead of Jule runtime calls.
- Use production-ready information.

Cons of enabling production compilation:
- Harder debugging.
- Longer compile time.
- Some subtle bugs can only occur with optimizations enabled by production compilation and can cause the executable to behave differently than expected. It is mostly related to the codes you write or use when using C/C++ interoperability.
- If the backend compiler you are using has some new optimizations or contains bugs, your code may run fast but not as expected. These types of optimization-related bugs can be difficult to track down.

## Optimization Options vs Production Compilation

Optimization options and production compilation focus on different things. Optimization options focus on achieving optimizations on the IR generated by your compiler. It doesn't interfere with anything else. Production compilation now focuses on compiling the IR you get when you want to compile software that is ready for production. Production compiler never enables the optimization flag. It focuses solely on compiling IR for production. If necessary, IR can remove things that are not required for production, but these changes are not improvements provided by optimization options. For best performance and optimization in production, optimization options and production compilation should be used together.

### Optimization Options

- Focus to code generation optimizations, better IR.
- Never do not touch backend compiler.

### Production Compilation

- Focus to faster executables as possible.
- Optimize code generation for better IR if necessary.
- Enable optimizations of backend compiler.
- Generate production-ready IR.
