The more I think of it, the more certain I am we could maybe do with just `subview`, i.e. renaming the whole thing. It would be easier to understand, I think...

I would propose a `ranges::subview(range_t, size_t, size_t)` as a customisation point that has a default implementation for certain range types. And I would propose `ranges::subview(range_t, it_t, it_t/sen_t)` as a customisation point that does not have a default implementation.
Checking whether something is sub-viewable, would be just checking if a call to the respective customisation point is valid; no concept would be need explicitly, although one could define one.

# `ranges::subview(range_t, size_t, size_t)` CPO

This CPO is customisation point for user-defined ranges. It already comes with the following default implementations:

```cpp
template <ranges::borrowed_range Rng>
    requires (ranges::contiguous_range<Rng> && ranges::sized_range<Rng>)
auto subview(Rng && rng, size_t front, size_t back)
{
    back = std::min(back, ranges::size(rng));
    return span{ranges::data(rng) + front, back - front};
}

template <ranges::borrowed_range Rng>
    requires (ranges::random_access_range<Rng> && ranges::sized_range<Rng>)
auto subview(Rng && rng, size_t front, size_t back)
{
    back = std::min(back, ranges::size(rng));
    return ranges::subrange{ranges::begin(rng) + front, ranges::begin(rng) + back};
}
```

And for certain views in the standard library we have specialisations:

std::string
```c++
auto subview(std::string const & rng, size_t front, size_t back)
{
    back = std::max(back, std::ranges::size(rng));
    return string_view{ranges::data(rng) + front, back - front};
}

auto subview(std::string const &&, size_t front, size_t back) = delete;
```

std::string_view
```c++
auto subview(string_view const & rng, size_t front, size_t back)
{
    back = max(back, ranges::size(rng));
    return string_view{ranges::data(rng) + front, back - front};
}
```

* span is handled by generic case
* ranges::subrange gets multiple specialisations (can handle some special-case sized subranges gracefully)
* ranges::empty_view gets specialisation
* ranges::iota_view gets specialisations
* ranges::transform_view over subviewable range get specialisation
* ranges::take_view and ranges::drop_view get specialisations
