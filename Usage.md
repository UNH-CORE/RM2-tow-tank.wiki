This page describes how to use the RM2 dataset using its Python package.

## Getting started

See `README.md` for necessary dependencies.


## Downloading (cloning) to local machine


## Generating figures

1. Open a terminal or command prompt in the experiment root directory.
2. Execute `python plot.py -h` to see plotting script options.

To generate and save all figures without opening them in new windows, execute

    python plot.py --all --save --no-show


## Working with the data

The experiment repo includes all the code used to process and visualize the data inside of a Python package called `pyrm2tt`, which contains `processing` and `plotting` modules. The best way to figure out how these work is to look at the functions called in the top level `plot.py` and `process.py` scripts. Inside the `pyrm2tt.processing` module there is a `Run` class, the encapsulates the data from an individual tow, and includes all the methods used to load the raw data, extract the quasi-steady duration, compute statistics, etc.


### Examples

Access the instantaneous power coefficient time series of run 12 from the `Perf-1.0` test matrix section:

```python
from pyrm2tt.processing import Run

run = Run("Perf-1.0", 12)
cp = run.cp
```


## Contributing


## Issues, bugs, feature requests

Use the integrated issue tracker on GitHub: https://github.com/UNH-CORE/RM2-tow-tank/issues