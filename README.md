# bidama-ugoki

ugoki (動き): motion — how a value moves over time: easing curves, tweens and springs, blended values, and a state advanced by a time step

ugoki (動き): a blue bidama: motion — how a value moves over time

## Use

In a project's Bluefile:

```
source("bidama-ugoki", "github:pleme-io/bidama-ugoki", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("ugoki", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/ugoki/ugoki.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/ugoki` with its history.
