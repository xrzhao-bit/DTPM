# DTPM — Performance Prediction for Configurable Software Systems with Limited Measurements

DTPM selects diverse configurations, constructs and evaluates interaction features, and uses validation feedback from a weighted combination of XGBoost and random forest to guide feature selection.

This repository contains the DTPM implementation and tools for verifying inputs and checking new runs. [budgets.csv](budgets.csv) lists the four measurement budgets for each of the nine systems.

## Run the full DTPM pipeline

Use GCC/G++ with C++17 and OpenMP, Python development headers, Boost headers and [NumCpp](https://github.com/dpilger26/NumCpp). Replace the example include path with the directory containing NumCpp.hpp. The environment variable supplies the header path without editing setup.py.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
CPLUS_INCLUDE_PATH=/absolute/path/to/NumCpp/include python setup.py build_ext --inplace
python -c 'import represent_data, new_dataframe_module'
```

### Input files

The existing datasets.zip archive contains all required inputs. The installer extracts only the 27 files used for the nine systems. [inputs.csv](inputs.csv) lists all 27 expected files, dimensions and SHA-256 hashes relative to datasets/. The installer accepts the following directories at the archive root or under datasets/. Raw test files alone are insufficient because test.py reads precomputed feature columns.

- `Raw data/{id}_AllNumeric_train.csv` and `Raw data/{id}_AllNumeric_test.csv`
- `transformed_test/{id}_AllNumeric_test.csv`

The identifiers are x264, lrzip, vp9, polly, Dune (Dune MGS), hipacc, hsmgp, javagc and sac. Keep the original splits unchanged for comparison.

```sh
python inputs.py datasets.zip --install
python select_represent_data.py
python check_runs.py samples
python train.py
python test.py
python check_runs.py test > fresh-summary.csv
```

Stop if a command fails. Installation verifies checksums and refuses to overwrite datasets/. Sampling creates 36 files under datasets/select_represent_data/. Each fixed sample is reused for 30 training repetitions. Training writes selected features under datasets/ours/ and models and weights under model/. Only load trusted, locally generated models.




