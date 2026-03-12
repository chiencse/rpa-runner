# How to Publish `rpa-runner` to PyPI

This guide explains how to package and publish your `rpa-runner` library to the Python Package Index (PyPI).

## Prerequisites

1.  **Register on PyPI**:
    *   Go to [pypi.org](https://pypi.org/) and create an account if you haven't already.
    *   (Optional but recommended) Go to [test.pypi.org](https://test.pypi.org/) and create an account for testing.

2.  **Install Build Tools**:
    Ensure you have `build` and `twine` installed locally:
    ```bash
    pip install build twine
    ```

## Step 1: Prepare the Package

1.  **Update Version**:
    Before publishing a new version, update the `version` in `setup.py` (e.g., `0.1.0` -> `0.1.1`).
    Also update `rpa_runner/__init__.py` if you have a version string there.

2.  **Clean Previous Builds**:
    Delete `dist/` and `build/` directories to ensure a clean build:
    ```bash
    # Windows (PowerShell)
    Remove-Item -Recurse -Force dist, build, *.egg-info
    
    # Linux/Mac
    rm -rf dist build *.egg-info
    ```

## Step 2: Build the Package

Run the build command from the root of `rpa-runner` (where `setup.py` is located):

```bash
cd rpa-runner
python -m build
```

This will create distribution files in the `dist/` directory:
- `rpa-runner-0.1.0.tar.gz` (Source distribution)
- `rpa-runner-0.1.0-py3-none-any.whl` (Wheel distribution)

## Step 3: Test Locally (Optional)

You can verify the built package works by installing it in a fresh virtual environment:

```bash
# Create a temporary venv outside
python -m venv test_env
source test_env/bin/activate  # or test_env\Scripts\activate

# Install the wheel
pip install dist/rpa_runner-0.1.0-py3-none-any.whl

# Test
rpa-runner --help
```

## Step 4: Validate with Twine

Check if the package description will render correctly on PyPI:

```bash
twine check dist/*
```

## Step 5: Upload to TestPyPI (Recommended)

Upload to the testing index first to check everything looks good:

```bash
twine upload --repository testpypi dist/*
```
(You will need your TestPyPI username and password/token).

Install from TestPyPI to verify:
```bash
pip install --index-url https://test.pypi.org/simple/ --no-deps rpa-runner
```

## Step 6: Upload to PyPI (Production)

Once you are confident, upload to the real PyPI:

```bash
twine upload dist/*
```
(You will need your PyPI username and password/token).

## Step 7: Done!

Your package is now available to the world via:
```bash
pip install rpa-runner
```
