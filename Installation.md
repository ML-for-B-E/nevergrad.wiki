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
Also use 
```
python -m nevergrad.benchmark rice_irrigation --output=outputs/2/rice_irrigation.csv --num_workers=4 --plot
```
* `--plot` to output plots
* `--output=_` to generate outputs in a specific folder
* `--num_workers=_` to parallelize the job on multiple cores