Ok, so this is rather big change. I would propose having a `ranges::make_subview()` CPO with the following properties:

1. `ranges::make_subview(range_t, it_t, it_t/sen_t)` as a customisation point that behaves similar to the previously conceived `ranges::reconstruct(range_t, it_t, it_t/sen_t)`. I would only give it a "fallback" for borrowed_ranges and I would give it a specialisation for certain contiguous ranges (see below).

2. `ranges::make_subview(range_t, size_t, size_t)` as a CPO that defaults to the respective implementations of `ranges::make_view(range_t, it_t, it_t/sen_t)`.

Note that it could also be called `ranges::subview` but I think this can easily be confused with `ranges::subrange` which incidentally is also a view. "make_subview" clearly indicates that it is a function that returns a new object.

The concept `ranges::subviewable(rng, a, b)` would be true if a call to `ranges::make_subview(rng, a, b)` is valid. [a and b are parameters of any type]

## Important changes over the reconstruct paper

* More general utility that gives a subview of another range.
* This includes non-views, e.g. `std::vector<int> &` → `std::span<int>`.
* There is no requirement that the returned type be the same is the input type; although this will be the case for *most* views passed to this function.
* Covers only the (range, it, sen)-capability of the reconstruct paper.
* Adds convenience interface with integers, e.g. `ranges::make_subview(vec, 7, 42)`.
* Only one user-facing customisation point.

## `ranges::subview(range_t, it_t, it_t/sen_t)` CPO

Default implementations:
```cpp
template <ranges::borrowed_range Rng>
    requires (ranges::contiguous_range<Rng> &&
              same_as<It, ranges::range_iterator_t<Rng>> &&
              sized_sentinel_for<Sen, It>)
auto make_subview(Rng &&, It it, Sen sen)
{
    return span{&*it, sen - it};
}

template <ranges::borrowed_range Rng>
    requires (same_as<It, ranges::range_iterator_t<Rng>> &&
              sentinel_for<Sen, It>)
auto make_subview(Rng &&, It it, Sen sen)
{
    return ranges::subrange{it, sen};
}
```

Note that we do not check whether `Sen` is the sentinel type of `Rng`, only that it is a sentinel type for `It`. This allows calling this CPO with two iterators even when the range is not common.

Custom behaviour for standard library types (as described in D1664 plus some):
* `string const` lvalue → `string_view` (also for mutable string?)
* `string_view` → `string_view`
* `span` is handled by generic case
* `ranges::subrange` is handled by generic case (or do we want contiguous subrange to be returned as subrange and not span?)
* `ranges::empty_view` → `ranges::empty_view`
* `ranges::iota_view` → `ranges::iota_view` (would this work for all?)
* `ranges::transform_view` over subviewable range → `ranges::transform_view` over subview
* `ranges::elements_view` over subviewable range → `ranges::elements_view` over subview
* `ranges::take_view` and `ranges::drop_view` over subviewable range → just subview or respective view over subview?

## `ranges::subview(range_t, size_t, size_t)` CPO

A CPO with the following implementation:

```cpp
template <ranges::borrowed_range Rng>
    requires (ranges::random_access_range<Rng> && ranges::sized_range<Rng>)
auto make_subview(Rng && rng, size_t front, size_t back)
{
    back = min(back, ranges::size(rng));
    front = min(front, back);
    return ranges::make_subview(forward<Rng>(rng), ranges::begin(rng) + front, ranges::begin(rng) + back);
}
```

This automatically adds custom behaviour for the standard library types customised above. I currently see no use-cases where this needs to be customisable and would propose only giving it this behaviour for now. Should we find cases where it is advantageous to customise this independently of the (it, sen)-version, we can open it to this behaviour later.

## Changes to other entities

the following adaptors/views get changed to return `ranges::subview()` if possible (as D1664 + split_view):
* views::take
* views::drop
* ranges::split_view (the new one)

## Further thoughts

I would actually like to see a `ranges::make_view(Rng)` customisation point that defaults to copying/fwding views and `ranges::make_subview(rng, begin(rng), end(rng))` otherwise. 
And I would like this to be considered by `views::all()` before anything else.
But this is much more radical and maybe worth exploring separately.