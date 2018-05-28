# Rand project policies

## Open participation

This project is open to contributions from anyone, with the main criteria of review being correctness, utility, project scope, and good documentation. Since we must sometimes reject new features in order to limit the project's scope, you may wish to ask first before writing a new feature.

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

## Scope of distribution code

This is as yet undecided; see https://github.com/rust-lang-nursery/rand/issues/290. In the mean time we have been accepting several additional distributions.