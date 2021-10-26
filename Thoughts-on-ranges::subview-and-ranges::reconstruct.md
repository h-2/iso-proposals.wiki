I propose having a `ranges::make_subview()` CPO with the following properties:

1. `ranges::make_subview(range_t, it_t, it_t/sen_t)` as a customisation point that behaves similar to the previously conceived `ranges::reconstruct(range_t, it_t, it_t/sen_t)`. It shall have a da default implementation for all borrowed_ranges, and I would give it a specialisation for certain contiguous ranges (see below).

2. `ranges::make_subview(range_t, size_t, size_t)` as a CPO that resolves to the respective implementations of `ranges::make_subview(range_t, it_t, it_t/sen_t)`.

Note that it could also be called `ranges::subview`, but I think this can easily be confused with `ranges::subrange` which incidentally is also a view. "make_subview" clearly indicates that it is a function (object) that returns a new object.

The concept `ranges::subviewable(rng, a, b)` would be true if a call to `ranges::make_subview(rng, a, b)` is valid. [a and b are parameters of any type]

## Important changes over the reconstruct paper

* More general utility that gives a subview of another range.
* This includes non-views, e.g. `std::vector<int> &` → `std::span<int>`.
* There is no requirement that the returned type be the same as the input type; although this will be the case for *most* views passed to this function.
* Covers only the (range, it, sen)-capability of the reconstruct paper.
* Adds convenience interface with integers, e.g. `ranges::make_subview(vec, 7, 42)`.
* Only one user-facing customisation point.
* No statements or assumptions about something being the same type ("reconstructable").
* If "reconstructability" is indeed required, one can check if the returned type is the same as the type passed to the CPO.

## `ranges::subview(range_t, it_t, it_t/sen_t)` CPO

Default implementations:
```cpp
template <ranges::borrowed_range Rng>
    requires (same_as<It, ranges::range_iterator_t<Rng>> &&
              sentinel_for<Sen, It>)
auto make_subview(Rng &&, It it, Sen sen)
{
    return ranges::subrange(it, sen);
}

template <ranges::borrowed_range Rng>
    requires (same_as<It, ranges::range_iterator_t<Rng>> &&
              sized_sentinel_for<Sen, It> &&
              ranges::contiguous_range<Rng>)
auto make_subview(Rng &&, It it, Sen sen)
{
    return span(it, sen);
}

template <ranges::borrowed_range Rng>
    requires (same_as<It, ranges::range_iterator_t<Rng>> &&
              sized_sentinel_for<Sen, It> &&
              ranges::contiguous_range<Rng> &&
              std::same_as<std::ranges::range_reference_t<Rng>, char const &>)
auto make_subview(Rng &&, It it, Sen sen)
{
    return string_view(it, sen);
}
```

Note that we do not check whether `Sen` is the sentinel type of `Rng`, only that it is a sentinel type for `It`. This allows calling this CPO with two iterators even when the range is not common.

The generic cases above already do the right thing for the following inputs:
* `string const` → `string_view`
* `string_view` → `string_view`
* `span` → `span` (in most cases, see below)
* `ranges::subrange` → `ranges::subrange`  (in most cases, see below)

The following standard library types would get custom behaviour (as described in D1664 plus some):
* `ranges::empty_view` → `ranges::empty_view`
* `ranges::iota_view` → `ranges::iota_view` (can we make this work for all iota_views?)
* `ranges::transform_view` over subviewable range → `ranges::transform_view` over subview
* `ranges::elements_view` over subviewable range → `ranges::elements_view` over subview
* `ranges::take_view` and `ranges::drop_view` over subviewable range → just subview or respective view over subview?

One thing to discuss is whether we want this CPO to return the same view if the input is a view, e.g. `span<char const> → span<char const>` or to return a more specialised view, e.g. `span<char const> → string_view`. Arguments can be made for either behaviour, i.e. trying to preserve the view type because we assume programmer intent for this specific type VS a more predictable, generic behaviour.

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

This automatically adds custom behaviour for the standard library types listed above. I currently see no use-cases where this needs to be customisable and would propose only giving it this behaviour for now. Should we find cases where it is advantageous to customise this independently of the (it, sen)-version, we can open it up to user customisaton later.

## Changes to other entities

the following adaptors/views get changed to return `ranges::subview()` if possible (as D1664 + split_view):
* views::take
* views::drop
* ranges::split_view (the new one)

## Further thoughts

It would be possible to add a `ranges::make_view(Rng)` customisation point that defaults to copying/fwding views and `ranges::make_subview(rng, begin(rng), end(rng))` otherwise. 

`views::all()` could be changed to consider this CPO, so this mechanism would be plugged into most view pipelines.