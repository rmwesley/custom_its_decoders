# custom_its_decoders
Decoders for ITS values that pycrate does not decode: Baudot (ITA2) country codes, OBU contract references from
VST + EID.

## Use it in another project
Declare `custom-its-decoders` as a dependency. It needs `axxes-asn-compiles` (not on PyPI): the application says
where both come from, e.g. in its requirements:
```
custom-its-decoders @ git+https://github.com/rmwesley/custom_its_decoders@main
axxes-asn-compiles @ git+https://github.com/rmwesley/axxes_asn_compiles@main
```
```python
from custom_its_decoders import custom_its_per_decoders
```

## Work on it
```
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ..\axxes_asn_compiles -e .
```
Both are installed in the venv, so PyLance finds them without PYTHONPATH or extra paths.
