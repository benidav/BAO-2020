# Late-time cosmic acceleration with uncorrelated BAO

Notebooks for **Benisty & Staicova 2021, A&A 647, A38** ([arXiv:2009.10701](https://arxiv.org/abs/2009.10701)).

We compile a set of BAO measurements chosen to be uncorrelated and combine them with cosmic chronometers, Pantheon SNe, quasars and GRBs to fit ΛCDM, wCDM and curved ΛCDM.

| File | Content |
|---|---|
| `uncorBAO.txt` | the uncorrelated BAO data set |
| `binned_data.txt` | binned Pantheon SNe |
| `CC.txt`, `Quasars.txt`, `GRB.txt` | cosmic chronometers, quasars, GRBs |
| `UnCorBAOwithTest.ipynb` | construction and tests of the BAO set |
| `LCDM_final.ipynb`, `wCDM_final.ipynb`, `OmegaK_final.ipynb` | MCMC fits for each model |

Requires `numpy`, `scipy`, `matplotlib`, `emcee`, `getdist`.

If you use this, please cite Benisty & Staicova 2021, A&A 647, A38.
