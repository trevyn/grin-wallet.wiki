```
cargo clippy 2>&1 | grep "clippy/master/index.html#" | sed 's/^ *//; s/help.*#//' | sort | uniq -c

https://rust-lang.github.io/rust-clippy/master/index.html#

   5 = bind_instead_of_map
   1 = bool_comparison
   9 = clone_on_copy
   3 = collapsible_if
   3 = collapsible_match
   2 = field_reassign_with_default
   1 = infallible_destructuring_match
   1 = iter_nth_zero
   3 = len_zero
  10 = manual_unwrap_or
   4 = match_like_matches_macro
   1 = module_inception
   1 = needless_bool
   2 = needless_lifetimes
   2 = needless_range_loop
  14 = needless_return
   1 = new_without_default
   2 = nonminimal_bool
   7 = option_as_ref_deref
   3 = ptr_arg
  26 = redundant_clone
   1 = redundant_closure
  58 = redundant_field_names
   6 = redundant_pattern_matching
   2 = redundant_static_lifetimes
  27 = single_component_path_imports
   3 = single_match
   4 = tabs_in_doc_comments
   8 = too_many_arguments
   1 = try_err
  54 = type_complexity
   5 = unnecessary_cast
   1 = unnecessary_mut_passed
   1 = unnecessary_unwrap
   8 = unnecessary_wraps
  11 = useless_conversion
  21 = useless_format
   1 = useless_vec
   4 = wildcard_in_or_patterns
   2 = wrong_self_convention