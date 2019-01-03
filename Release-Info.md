## Release SHA sums

These are the SHA sums of the actual installed releases. They are the SHA sums included in the `octave_app_diagnostic_dump` output, which you can compare to this list to see if an install has been altered.

They are calculated like this:
```
cd /Applications/Octave-<version>.app
tar c . | shasum -a 256
```

###  SHA sums

| Release | SHA sum |
| ------- | ------- |
| 4.4.1-beta1 | fede6daf9fbd51202fc20cf1deedd14d2debce5fbd3c9c51d7ce6cd67b182bc6 |
| 4.4.0 | f9c94ae5a2ef28555806354d9d2a513d7c5aef4e7108df7b9a7d76346febb5ea |