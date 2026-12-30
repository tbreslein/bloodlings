# Bloodlings outline

Bloodlings is a set of small, broken Blood programs you fix one at a time.
Each exercise teaches one concept; when a feature has several rules (linear
types, effects, failure handling), it gets several small exercises instead of
one large one. All 129 exercises are implemented.

Companion reading: `blood guide`, `blood guide language`,
`blood guide packages`, `blood guide effects`, and `blood guide testing`.

## Part 1 — Foundations

1. **0001_hello** — tests and a function returning a value *(implemented)*
2. **0002_interpolation** — `$name`, `${expr}`, and `$$` in strings *(implemented)*
3. **0003_namespaces** — dotted namespaces and qualified calls (no imports) *(implemented)*
4. **0004_bindings** — `let` is mutable by default; type annotations and shadowing *(implemented)*
5. **0005_integers** — `u8`–`u64`, `i8`–`i64`, typed literals *(implemented)*
6. **0006_arithmetic** — `+ - * / %` and precedence *(implemented)*
7. **0007_compound_assignment** — `+=`, `-=`, `*=`, bitwise and shift forms *(implemented)*
8. **0008_conversions** — `.to_u64()`, `.to_i64()`, widening and narrowing rules *(implemented)*
9. **0009_booleans** — `bool`, `&&`, `||`, `!`, short-circuiting *(implemented)*
10. **0010_comparisons** — `== != < <= > >=` and unsigned widening *(implemented)*
11. **0011_strings** — `str` literals, escapes, `len()`, no `+` on strings *(implemented)*
12. **0012_raw_strings** — `r"..."`, `r#"..."#`, and `"""` block strings *(implemented)*
13. **0013_chars** — Unicode character literals and their integer slot type *(implemented)*
14. **0014_functions** — parameters, return types, and the last-expression value *(implemented)*
15. **0015_early_return** — `return` to exit a function early *(implemented)*
16. **0016_if_else** — `if`/`else`, `else if`, and `if` as a value *(implemented)*
17. **0017_if_is** — `if x is .Some(v)` and alternative `|` patterns *(implemented)*
18. **0018_while** — `while` loops and updating a local counter *(implemented)*
19. **0019_while_is** — `while expr is .Some(v)` loops *(implemented)*
20. **0020_for_ranges** — `0..n` and `1..=n` range loops *(implemented)*
21. **0021_for_collections** — `for x in xs` and `for x in mut xs` *(implemented)*
22. **0022_for_else** — `for ... else`, `break` values, and search loops *(implemented)*
23. **0023_loop_state** — stateful `loop (i: u64 = 0) { ... continue(..) }` *(implemented)*
24. **0024_match_basic** — `match` on enums and exhaustiveness *(implemented)*
25. **0025_match_patterns** — guards, `|`, literal patterns, and `match` on `str` *(implemented)*
26. **0026_let_else** — `let .Some(v) = x else { ... }` and refutable bindings *(implemented)*
27. **0027_tuples** — tuples, `.0`/`.1`, and tuple destructuring *(implemented)*

## Part 2 — Data and abstraction

28. **0028_structs** — declare a struct, construct it, read fields *(implemented)*
29. **0029_struct_fields** — write fields, field shorthand, nested structs *(implemented)*
30. **0030_struct_defaults** — default field values and omitted fields *(implemented)*
31. **0031_struct_update** — struct update syntax `..old` *(implemented)*
32. **0032_enums_unit** — unit-only enums and matching variants *(implemented)*
33. **0033_enums_payload** — tuple and single-field payload variants (Rules P and P′) *(implemented)*
34. **0034_enums_named** — multi-field named variants and destructuring with `..` *(implemented)*
35. **0035_methods** — companion methods `fn Type.method(...)` and dot calls *(implemented)*
36. **0036_methods_mut** — methods that take a `mut` receiver *(implemented)*
37. **0037_consts** — `const` items and using them in expressions *(implemented)*
38. **0038_refined_types** — `type Percent = u64 where self <= 100` and `.check` *(implemented)*
39. **0039_traits** — declare a `trait` and write an `impl` *(implemented)*
40. **0040_trait_bounds** — generic `<T: Trait>` functions and dispatch through bounds *(implemented)*
41. **0041_derive_eq** — `@derive(Eq)` makes `==` work on structs and enums *(implemented)*
42. **0042_derive_ord** — `@derive(Ord)` makes `<`, `>`, and `.cmp()` work *(implemented)*
43. **0043_derive_copy** — `@derive(Copy)` value semantics *(implemented)*
44. **0044_derive_show** — `@derive(Show)` and formatting with `std.text.show` *(implemented)*
45. **0045_generics_functions** — generic functions, inference, explicit `<T>` calls *(implemented)*
46. **0046_generic_types** — generic structs and type inference *(implemented)*
47. **0047_closures** — inline and trailing brace closures `x => ...` *(implemented)*
48. **0048_closure_capture** — capturing outer locals in a closure *(implemented)*
49. **0049_callback_types** — `A -> B` parameters versus stored `fn(A) -> B` *(implemented)*
50. **0050_zero_arg_closures** — `() -> R` callbacks and `{ => ... }` literals *(implemented)*

## Part 3 — Collections and text

51. **0051_option** — `.Some`/`.None`, `is`, `unwrap_or`, and `.map` *(implemented)*
52. **0052_result** — `.Ok`/`.Err`, `is_ok`/`is_err`, `.ok()`/`.err()` *(implemented)*
53. **0053_vec_basics** — `Vec.new`, `push`, `pop`, `len`, `.clear()` *(implemented)*
54. **0054_vec_access** — `v[i]` versus `get_view` versus `get`/`get_cloned` *(implemented)*
55. **0055_vec_owned_ops** — `take`, `replace`, `swap_remove`, `truncate` *(implemented)*
56. **0056_vec_sort** — `sort` and `sort_by` with closures *(implemented)*
57. **0057_vec_filter** — `filter`, `retain`, `find`, `any`, `for_each` *(implemented)*
58. **0058_map** — `Map.new`, insert, contains, `get_view`/`lookup`, remove *(implemented)*
59. **0059_ordered_map** — `OrderedMap` insertion order kept across `remove` *(implemented)*
60. **0060_set** — `Set` insert, remove, contains, and `items_view` *(implemented)*
61. **0061_map_iteration** — `for_each` and `for_each_mut` on maps *(implemented)*
62. **0062_derive_hash** — `@derive(Hash)` and custom keys in `Map`/`Set` *(implemented)*
63. **0063_arrays_slices** — `[T; N]`, `[T]` parameters, range slicing, auto-borrow *(implemented)*
64. **0064_bytes** — `std.bytes.Bytes`: push bytes and text, `view_of`, `into_vec` *(implemented)*
65. **0065_utf8** — `.chars()` (refined `Char`), boundaries, and `from_utf8` / `Malformed { at }` *(implemented)*
66. **0066_arena** — `provide { std.mem.Arena }`, `std.slice.new`, block lifetimes *(implemented)*
67. **0067_box** — `Box<T>`: `new`, `get`, `view`, `set`, `take`, `into_inner`, linear values *(implemented)*
68. **0068_recursive_types** — recursive enums through `Box` or `Vec` *(implemented)*

## Part 4 — Ownership, views, and linear types

69. **0069_read_borrows** — parameters borrow by default; returning an owner *(implemented)*
70. **0070_mut_borrows** — `mut` parameters, call-site `mut`, dot-call receivers *(implemented)*
71. **0071_move_params** — `move` parameters and consuming a caller's value *(implemented)*
72. **0072_clone_owned** — `.clone()`, `.to_owned()`, Copy versus Clone *(implemented)*
73. **0073_views** — `view T` parameters and returning `view T` *(implemented)*
74. **0074_view_str** — `view str` slices and keeping the lender alive *(implemented)*
75. **0075_get_view_live** — `get_view`/`get_cloned` and `live_view` conflicts *(implemented)*
76. **0076_linear_struct** — declare a `linear struct`, construct it, must consume it *(implemented)*
77. **0077_linear_consume** — consuming functions, moves, and returning a fresh value *(implemented)*
78. **0078_linear_methods** — consuming methods and public constructors for linear types *(implemented)*
79. **0079_linear_branches** — consuming a linear value on every branch *(implemented)*
80. **0080_linear_enum** — `linear enum` variants with linear payloads and `match move` *(implemented)*
81. **0081_linear_fields** — linear handles stored inside another struct *(implemented)*
82. **0082_linear_option** — `Option<linear T>`, `let ... else`, and `match move` *(implemented)*
83. **0083_linear_generics** — `?Discard` bounds and passing linear values generically *(implemented)*
84. **0084_linear_defer** — releasing a linear value with `defer` on scope exit *(implemented)*

## Part 5 — Failures and cleanup

85. **0085_error_struct** — `fails { E }`, `fail E { .. }`, and error structs *(implemented)*
86. **0086_error_enum** — error enums with several variants *(implemented)*
87. **0087_try_fails** — `?` propagation through `fails` rows *(implemented)*
88. **0088_try_option** — `?` early-returning `.None` in Option functions *(implemented)*
89. **0089_catch_basic** — `try { ... } catch { ... }` arms and guards *(implemented)*
90. **0090_catch_multi** — multiple error types, `|` arms, `_ => ?`, and last-arm bindings *(implemented)*
91. **0091_default_value** — `??` for failures and `Option` *(implemented)*
92. **0092_defer** — `defer`, LIFO order, and scope exit *(implemented)*
93. **0093_defer_structured** — `defer` on returns and breaks, not traps *(implemented)*
94. **0094_errdefer** — `errdefer` runs only on failure; ordering with `defer` *(implemented)*
95. **0095_errdefer_linear** — `errdefer` cleanup of owned linear resources *(implemented)*
96. **0096_requires** — `requires` preconditions on free functions *(implemented)*
97. **0097_ensures** — `ensures { r => ... }` postconditions *(implemented)*

## Part 6 — Effects and services

98. **0098_service_declare** — declare a `service`, call it with `needs` *(implemented)*
99. **0099_layer_impl** — implement `layer Service.Impl: Service` *(implemented)*
100. **0100_provide_layer** — `provide { Layer }` at roots and swap implementations *(implemented)*
101. **0101_default_layer** — service default layers and automatic `needs` wiring *(implemented)*
102. **0102_stateful_layer** — layer constructor params and `let` steps *(implemented)*
103. **0103_forwarding_layer** — `layer Service.Wrap: Service needs { Service } { ... .. }` *(implemented)*
104. **0104_layer_stack** — several middleware layers in one `provide` and their order *(implemented)*
105. **0105_bundles** — composite `layer` groups and `provide`/`needs` the group *(implemented)*
106. **0106_host_needs** — narrow `std.sys.*` services and propagating `needs` through helpers *(implemented)*
107. **0107_host_provide** — `provide { std.sys.Host }` and lazy capability cost *(implemented)*
108. **0108_test_layers** — `Clock.Fixed`, `Stdio.Capture`, `MemFs` in tests *(implemented)*
109. **0109_layer_fails** — layers narrowing or omitting a service operation's `fails` row *(implemented)*
110. **0110_layer_cleanup** — `defer` cleanup and freeing linear state in layers *(implemented)*

## Part 7 — Tooling, I/O, FFI, concurrency, and capstones

111. **0111_sibling_tests** — `foo_tests.blood`, private helpers, and targeted `blood test` *(implemented)*
112. **0112_seeded_tests** — `(seed: u64)` tests across seeds 0 to 7 *(implemented)*
113. **0113_json_encode** — `@derive(std.Json)` encode/decode round trip *(implemented)*
114. **0114_json_cursor** — walking JSON without allocating with `std.json.Cursor` *(implemented)*
115. **0115_args_and_exit** — `main() -> u8`, `std.os.args()`, `Stdio` needs and `fails` *(implemented)*
116. **0116_fs_io** — `std.sys.Fs`, `TempDir`, `std.path.join`, cleanup on failure *(implemented)*
117. **0117_packages** — `package.blood`: `version`, `entry`, `caps`, deps, `ffi` *(implemented)*
118. **0118_repr_layout** — `@repr(C)` layout, `size_of`/`align_of` *(implemented)*
119. **0119_ffi_export** — `@export` / `extern service` and calling C *(implemented)*
120. **0120_concurrency_fork** — `scope` and `fork` with owned captures *(implemented)*
121. **0121_concurrency_shared** — `Shared<T>`, `.share()`, and linear release rules *(implemented)*
122. **0122_concurrency_mutex** — `Mutex<T>`, `with_mutex`, and mutation across tasks *(implemented)*
123. **0123_concurrency_channel** — linear `Channel<T>`/`Sink<T>` message passing *(implemented)*
124. **0124_concurrency_tasks** — `Tasks.Deterministic` and parallel map/for *(implemented)*
125. **0125_capstone_cli** — a tested CLI: args, files, failures, and effects *(implemented)*
126. **0126_capstone_service** — a service-backed library with a linear resource *(implemented)*

## Part 8 — Added in Blood 0.0.26–0.0.28

127. **0127_non_empty_vec** — `NonEmptyVec`: `one`, `push`, `first`/`last`, non-emptying `pop` *(implemented)*
128. **0128_option_cloned** — `Option<view T>.cloned()` into an owned `Option<T>` *(implemented)*
129. **0129_service_defaults** — default parameter values on service operations *(implemented)*

## Exercise conventions

- Directory name is `NNNN_name`; each holds one exercise `.blood` file in its
  own namespace.
- One concept per exercise. Do not combine a type-system rule with an I/O
  task; put the combination in a capstone.
- Start compile-clean with tests that fail so the task is visible.
- Explain the goal in the header comment, put hints on `// HINT:` lines.
- End with `// I AM NOT DONE`; the runner requires it to be deleted even if
  tests pass.
- Solutions are not shipped; `hint` and the standard library docs are.
