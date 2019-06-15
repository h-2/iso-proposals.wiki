| Key               | Value                                             |
|-------------------|---------------------------------------------------|
| Document Number:  | tba                                               |
| Date:             | 2019-06-15                                        |
| Reply-To:         | Hannes Hauswedell (h2 AT fsfe.org)                |
| Audience:         | LEWG                                              |

## Introduction

Many views are currently specified in the draft standard, most of them as part of the ranges library, `span` as part of the containers library and `basic_string_view` (published in the IS) as part of the strings library.
Whether or not it is possible to iterate over `const` objects of such a view type – and what the semantics of `const`-iterating it are – depends strongly on the view type and is currently very inconsistent.
We don't think the inconsistencies can be fixed in time for C++20 so we propose to remove the ability to `const`-iterate all of the views defined in the ranges library.
Re-adding the ability to `const`-iterate at a later point in time will not be breaking whereas keeping `const`-iterability now and resolving any of the inconsistencies later would be.

## Motivation and Scope

The most simple and well-known views in the standard are `basic_string_view` and `span`, both already have behavior that is likely to cause some confusion:

```cpp
void foo(string_view & s)
{
    s[0] = 'a'; // error; string_views are "always const"
}

void bar(span<char> const & s)
{
    s[0] = 'a'; // no error; spans are "shallow-const"
}
```

For views from the ranges library it gets more complicated, some are never `const`-iterable, e.g. `ranges::filter_view`, and for others it depends on the features of the underlying range, e.g. `ranges::reverse_view` is only `const`-iterable if the underlying range models `ranges::CommonRange`.
The reasons for certain views not being `const`-iterable are described in [P0789](https://wg21.link/P0789).

What about those views from `ranges::` that are `const`-iterable, what are the semantics? Surprisingly the semantics of `const`-iterating the views, i.e. the question whether `const`-ness is propagated to the underlying range ("deep const") or not ("shallow const") also depends on the underlying range: If the underlying range models `ranges::View` the behavior is "deep const", otherwise it is "shallow const". It is not clear if this inconsistency was by-design or merely a side effect of the current style of implementation (views are stored in other views as members/by value leading to the "deep const" behavior while non-views are wrapped into `ref_view` which creates a layer of indirection resulting in "shallow const" behavior).

These inconsistencies are grave, questions and confusion around this topic have spawned the largest and most controversial discussions in the ranges reference implementation (range-v3), e.g. [ericniebler/range-v3#385](https://github.com/ericniebler/range-v3/issues/385).
The implications of "deep view" behaviour in regard to other wrapped views became known quite late and surprised also Eric Niebler as the original author, see [ericniebler/range-v3#925](https://github.com/ericniebler/range-v3/issues/925).

Removing `const`-iterability now means preventing inconsistencies, confusion and breakage through "defect-fixes" later on. It does not prevent us from adding it back again when a better design has been found.

## Impact on the Standard

This proposal includes changes to

  * the current draft standard
  * [P1035](https://wg21.link/p1035) (most of it currently @ LWG)

All proposed changes are library changes and none of the proposed changes affect the published international standard.

The proposal targets C++20, because applying these changes afterwards would be breaking.

## Design Decisions

The inconsistencies in the draft standard could be resolved by

  1. consistent "deep const"
  2. consistent "shallow const"
  3. no `const`-iterability

Nobody is suggesting 1. at the moment so we won't elaborate on this further. Although we do note that it could be re-evaluated at a later point if we follow 3. now.

### Consistent "shallow const"

Allowing for some views to be `const`-iterable and others not while enforcing consistent "shallow const" behavior (also for views that wrap other views) would be a change less invasive than the proposed removal of `const`-iterability.
However, we see problems with this design that have not yet been discussed (to our knowledge). One of them is that the standard library promises that it is safe to call `const` qualified member function from multiple threads, but this is not true for a view's `const`-qualified `begin()`, because that could call a non-`const`-qualified `begin()` on the underlying range.

### No `const`-iterability

We propose to remove all `const`-qualified member functions / remove the `const` qualification from the existing member functions for all views in the ranges library.
This seems like a radical change and a reduction of features – however, we want to stress that a significant number of views already are not `const`-iterable. This has the implication that even following the current draft standard a generic interface needs to accept its parameters by forwarding reference and not by `const &`. Eric Niebler has always recommended this as best practice for the range-v3 library.
More generally speaking there is little benefit to using `const` views at all since "shallow const" implies no protection of the data of the underlying range.
In fact one could argue (based on above examples) that `const` views provide a false sense of protection (e.g. thread-safety is not guaranteed).

### `basic_string_view` and `span`

`basic_string_view` is already published and cannot be changed anymore without breaking existing code.
`span` on the other hand could still be adapted. To establish consistency with the views in `ranges::` we propose to also remove `const`-iterability from `span`. However, we perceive this change as less important, because `span` is defined separately anyhow and does not share the aforementioned problems (it doesn't operate on an underlying range, but directly on contiguous memory).

Changing `span` could be polled separately from changing the views in `ranges::`.

## Technical Specifications

...

## Acknowledgements

Thanks to Eric Niebler for taking the time to respond to endless questions on the range-v3's bug tracker.

## References

  * [81-comments-thread](https://github.com/ericniebler/range-v3/issues/385)) on `const` and ranges at the range-v3 library
  * [lib-ext reflector thread](http://lists.isocpp.org/lib-ext/2019/01/9556.php) on this topic
