# Bovine Leukemia Virus — Machine Learning for Status Classification

**Can genetic and immune markers help distinguish cattle with different BLV-related disease status?** We compared a random forest and an artificial neural network using BoLA-DRB3 alleles, CD4, CD8, CD21 and the CD4/CD8 ratio.

## What we found

Both models detected two of the five positive cases in the 25-case test set. The random forest made fewer errors among negative cases.

| Model | Accuracy | Sensitivity | Specificity |
| --- | ---: | ---: | ---: |
| Random forest | 84% | 40% | 95% |
| Neural network | 76% | 40% | 85% |

These results describe a single test split. The low sensitivity and small sample warrant caution. The study evaluated recorded disease status, leaving prediction of future progression an open question.

## My contribution

As a co-author, I helped frame the research question and advised the team on machine learning methodology. I did not write the model code.

## Code and attribution

The original notebooks are hosted by [@arefafzali](https://github.com/arefafzali). The local copies below are adapted from those implementations.

| Model | Original repository | Local notebook |
| --- | --- | --- |
| Random forest | [BolADRB3-RF-CD](https://github.com/arefafzali/BolADRB3-RF-CD) | [Open notebook](notebooks/01_random_forest.ipynb) |
| Neural network | [BolADRB3-NN-CD](https://github.com/arefafzali/BolADRB3-NN-CD) | [Open notebook](notebooks/02_neural_network.ipynb) |

## Related article

*A Machine Learning-Assisted Framework for Predicting Bovine Leukemia Virus Disease Progression Through BoLA-DRB3 Alleles and Cellular Immune Markers*

Accepted for publication in **Advances in Virology**.

## Running the notebooks

The study data are private. With authorized access, place the original workbook at `data/BolADRB3.xlsx` and run the following from the repository root in a fresh Python environment.

```bash
python -m pip install -r requirements.txt -r requirements-optional.txt
python -m jupyter lab
```

The second requirements file supplies the local notebook interface. Open either notebook and run its cells in order. Clear outputs before committing changes. Git ignore rules cannot hide outputs embedded in a tracked notebook.

## Differences from the original notebooks

- Both copies use a relative workbook path and omit saved outputs and Colab metadata.
- The random forest accumulator starts empty. This excludes two uninitialized matrices from the mean across 2,000 runs.
- The neural network copy retains the two-branch model, uses numeric indicator columns and omits legacy experiments and manual calculations.

The table reports manuscript results. These edited notebooks have not been run against the original data. Exact results may vary with random initialization and software versions.
