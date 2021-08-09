First of all, sorry for being late with this. As a co-author of the paper, I should have sent this in earlier.

## (It, It) where It != Sen

Current wording for P1664 creates `reconstruct()` friends for types to mark them as reconstructible.

For `subrange` it looks like this:

```cpp
friend constexpr auto
reconstruct(in_place_type_t<subrange>, I first, S last) noexcept
{
     return subrange(std::move(first), std::move(last));
}
/* second overload omitted */
```

For `iota_view` it looks like this:
```cpp
friend constexpr iota_view
reconstruct(iterator first, sentinel last) noexcept
{
    return iota_view(std::move(first), std::move(last));
}
```

The problem here is that `I/iterator` and `S/sentinel` can be different types. Later on, when we re-specify the behaviour of `views::take(r, 3)`, we call:
```cpp
ranges::reconstruct(in_place_type<T>, E, ranges​::​begin(E), ranges​::​begin(E) + min<D>(ranges​::​size(E), F))
```
Note that the last argument here is not of the sentinel type, but instead of the iterator-type. If the sentinel-type is different from the iterator, there will be no corresponding overload. This problem was previously found for P1739 and is discussed under
https://cplusplus.github.io/LWG/issue3407

There are two ways to resolve this:
1. Change `views::take()` to also require `ranges::common_range`, i.e. the type of the sentinel must be the same as of the iterator. This was rejected as the solution for LWGi3407, because it would lead to ranges being treated differently by `views::take` and `views::drop` [views::drop is unaffected by this as it always passes through the original sentinel].
2. Return a different type: over (it, it) instead of (it, sen). This was the proposed solution for LWGi3407 and is apparently what MSVC implemented in their standard library.

If we want to go by 2., we need to add for subrange (note the different return type):

```cpp
friend constexpr auto
reconstruct(in_place_type_t<subrange>, I first, I last) noexcept
{
     return subrange<I>(std::move(first), std::move(last));
}
/* second overload similarly */
```

and for `iota_view` (note the different return type):
```cpp
friend constexpr auto
reconstruct(iterator first, iterator last) noexcept
{
    return ranges::iota_view(*first, *last);
}
```
I assume here that namespace-qualifying the type results in CTAD and a different type from the one that is injecting the friend, but I am not 100% sure about this.

We could constrain these to only be defined if the iterator and sentinel types differ.

## Questions regarding range_iterator_reconstructible_range

Is the `range` parameter the range **before** reconstruction (i.e. its begin and end are different from first and last) or **after** reconstruction (its begin and at are first and last).

The second `reconstruct()` overload for subrange seems to indicate the latter (it assumes that the size of `range` is the size of the reconstructed range), *but* the changes to `views::take()` and `views::drop()` seem to indicate the former, because the range before taking/dropping is passed as the range argument. In combination this means, that passing a subrange with StoreSize of 5 to `views::take(3)` will result in subrange with StoreSize 5 although the range actually is of size 3.

## Typos / minor things

* The return type of reconstruct for `basic_string_view` should be `basic_string_view` and not `basic_string` I think
* The first overload of reconstruct for subrange needs to be changed to always return a subrange without StoreSize as it can never provide the size.