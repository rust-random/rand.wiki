# Rand project policies

## Open participation

This project is open to contributions from anyone, with the main criteria of review being correctness, utility, project scope, and good documentation. Since we must sometimes reject new features in order to limit the project's scope, you may wish to ask first before writing a new feature.

## Breaking changes

What *is* considered a breaking change?

1. Almost any adjustment to the existing API; exceptions are adding items and extending some enums.
2. Changing the output of a function, when fed the same input (assuming the API does not change). This is dubbed **value stability**, and is dependent on the function.

This is still under planning; see https://github.com/rust-lang-nursery/rand/issues/408. In general, before the 1.0 release:

- most API changes are considered breaking and require a minor version bump
- value stability is expected for `RngCore` and `SeedableRng` functions and changes require a minor version bump
- distribution code and `Rng` functions are still in flux and changes do not require minor version bump (though probably will later)
- a few things like `StdRng` are marked as explicitly not requiring value stability

After the 1.0 release, in theory, everything deterministic (i.e. internal) should be value stable with a few explicit exceptions.

## New PRNGs

We do not accept proposals to add new PRNGs to the project based on very new
algorithms until these algorithms have been formally **published** and enough
time has elapsed to allow **significant third-party review**.

Rationale, as [posted by](https://github.com/rust-lang-nursery/rand/issues/464#issue-323978243) @pitdicker:

> In the past couple of weeks it was suggested to include some very new PRNGs in Rand, like a [fast key-erasure AES variant](https://github.com/rust-lang-nursery/rand/issues/299), [Xoshiro](https://github.com/rust-lang-nursery/rand/pull/428), and [Randen](https://github.com/rust-lang-nursery/rand/issues/462).
>
> New PRNG designs are created frequently, possibly monthly. Some come with a paper, others are a github repro and/or a blog post. The author will write something praising the highlights, having designed it to the best of his abilities. People get excited about it, and may want to add it to Rand directly.
>
> It will take longer before others, equally or more knowledgeable than the author, can have a good look at it. *Many* PRNGs, both normal but especially CSPRNGs, don't make it through the 'second round'.
>
> That is why, as a policy, I would propose to not accept any PRNGs in Rand that haven't yet build up some kind of good track record.

## Use of `unsafe`

Using `unsafe` is sometimes required, sometimes not. Within Rand most existing uses are for performance reasons.

Policy: `unsafe` code must be clear and easy to review. This includes all input parameters (often the safety of `unsafe` code depends on values calculated outside the `unsafe` block). If at all possible, code critical to the safety of an `unsafe` block should be confined to a single function; if this is not possible then the function must be marked `unsafe`.

## Scope of distribution code

This is as yet undecided; see https://github.com/rust-lang-nursery/rand/issues/290. In the mean time we have been accepting several additional distributions.