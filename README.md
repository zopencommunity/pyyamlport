# pyyaml

[PyYAML](https://pyyaml.org/) for z/OS, built against the
[libyaml](https://github.com/zopencommunity/libyamlport) zopen already ships.

## Install

```sh
zopen install pyyaml
```

or, into a virtual environment:

```sh
export PIP_EXTRA_INDEX_URL="https://repo.zopen.community/pypi/wheels/simple/"
export PIP_CONSTRAINT="https://repo.zopen.community/pulp/content/constraints/zopen-constraints.txt"
pip install pyyaml
```

## Notes for this platform

PyYAML installs from its sdist on z/OS without any port at all — but silently,
as **pure Python**. Its C extension is optional and the build quietly falls back
when it cannot find libyaml, so nothing fails; `yaml.load` is simply several
times slower and `yaml.CLoader` does not exist.

This port sets `PYYAML_FORCE_LIBYAML=1` and points the build at the libyaml
already installed, so the wheel ships the `_yaml` extension. The tests assert
that `CLoader` and `CDumper` are present rather than only that YAML round trips,
since every round-trip check passes on the fallback too.
