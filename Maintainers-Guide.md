# 👋 Welcome
This guide is aimed at providing maintainers with the necessary tools and information to maintain the repository.

# 📋 Pull Requests
All changes to profiles require a Pull Request (PR). Creators / Contributors will make these and its up to you to ensure they are consistent / correct. Each PR requires at least `1` review prior to merge - this cannot be the original creator. I've outlined how to approve PRs and some common mistakes to watch out for.

## How to approve a PR


## Common Mistakes
### Inconsistent Version Numbering
Creators may upload their updated files, but they may forget to update `profile.json` or the 

#### Example
Here, the `.py` file version number is inconsistent with the one in the `.json`. You should aim to clarify with the editor or update it yourself if the mistake is obvious.

`egnx-pyreegue-hinshee.py`
```
version = 1.6
msfs_mode = 1
icao = "egnx"
```

`profile.json`
```
{
    "ProfileICAO": "EGNX",
    "Scenery": "Pyreegue",
    "Creator": "Hinshee",
    "Version": 1.5,
```