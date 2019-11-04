# Installation

1. `git clone` this repo
1. `virtualenv --no-site-packages virtualenv`
1. `source virtualenv/bin/activate`

# Create a package

1. `pip install --upgrade pip setuptools wheel`
1. `pip install tqdm`
1. `pip install --user --upgrade twine`

Edit `setup.py` and then run: `python setup.py bdist_wheel`