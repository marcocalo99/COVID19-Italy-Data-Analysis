# COVID-19 in Italy · An exploratory analysis of daily cases

**Marco Calò** · Scientific computing coursework

How well can a smooth growth curve describe the rise and fall of daily case counts? This [Jupyter notebook](studiocovid.ipynb) explores Italian data for the period labelled 12 March–8 August 2020 in the figures.

## Data

The notebook reads [prova.txt](prova.txt). Each row contains a daily count followed by a day index. The code subtracts 17 from the index before plotting. The repository also includes [daticoviditalia.txt](daticoviditalia.txt), which is not read by the notebook.

## Method and outputs

The notebook models cumulative counts with a Gompertz curve. Differences between successive days give the expected daily counts for a Poisson model. It uses SciPy for numerical optimisation and emcee for posterior sampling with 16 walkers and 2,000 steps.

The saved figures compare the observations with the fitted curve and show the sampling traces and joint parameter distributions. The first 100 steps per walker are discarded for the corner plot.

## Running the notebook

From the repository directory, in a Python environment, run

```bash
python -m pip install jupyterlab numpy scipy matplotlib emcee corner tqdm
jupyter lab studiocovid.ipynb
```

Keep the input file beside the notebook. The random seed is not fixed, so repeated runs can yield different samples.

## Interpretation

This is an archived coursework analysis. The original likelihood code assigns a zero log contribution when a computed Poisson probability is zero. This can artificially favour poorly fitting parameters. A reanalysis should use the Poisson log probability directly and check convergence before interpreting uncertainty intervals.
