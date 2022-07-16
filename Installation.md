## How to run a crop simulation?
If it is your first time, please create a venv, ideally in your local repo nevergrad.

```
cd nevergrad
python -m venv venv
```

Now I assume a Linux environment. Adapt the following commands accordingly.

```
source venv/bin/activate
pip install -r requirements/bench.txt
pip install -e .
python -m nevergrad.benchmark irrigation
```