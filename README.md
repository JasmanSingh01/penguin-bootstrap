# How Much Heavier Are Male Adélie Penguins?

Estimating the difference in mean body mass between male and female Adélie penguins, and using the bootstrap to measure how precise that estimate is.

## Result

In this sample of 146 birds, males are on average **675 g heavier** than females (**95% bootstrap interval: 575 to 773 g**).

| Method | Estimate (g) | Standard error (g) | 95% interval (g) |
|---|---|---|---|
| Bootstrap, resampling birds within each sex | 674.7 | 50.8 | 575.0 to 772.9 |
| Welch t interval | 674.7 | 51.4 | 573.0 to 776.3 |
| Bootstrap, resampling whole nests | 674.7 | 47.0 | 584.5 to 767.6 |

All three methods lead to the same conclusion.

## Questions

1. **How large is the difference, and how precisely is it estimated?** About 675 g, with a standard error of about 51 g. The bootstrap and Welch intervals agree to within 4 g at both ends.
2. **Do the random seed and the number of resamples matter?** Only slightly. Changing the seed moved the upper end of the interval by 7.9 g with 2,000 resamples, and by 2.4 g with 20,000.
3. **What does shuffling the sex labels measure?** It shows what differences would look like if sex were unrelated to mass. None of 9,999 shuffles reached the observed difference (p = 0.0001). This does not measure the size of the difference, so the interval is the main result.
4. **Does it matter that the birds were sampled in nesting pairs?** Not much here. The masses of mates are only weakly related (r = 0.15, p = 0.20), and resampling whole nests gives a slightly narrower interval.

## What the code does

Everything is in `code.ipynb`, which runs in this order:

1. Loads the two data files, counts the missing values and keeps the Adélie penguins with a recorded sex and body mass.
2. Summarises and plots body mass by sex.
3. Calculates the difference in means, then resamples the birds 20,000 times (the bootstrap) to get a standard error and a 95% interval.
4. Calculates the Welch t interval and checks it against SciPy.
5. Repeats the bootstrap with another seed and fewer resamples to see how much the results move.
6. Shuffles the sex labels 9,999 times (a permutation test).
7. Works out which birds shared a nest, then repeats the bootstrap by resampling whole nests.
8. Saves the plots and tables.

## Data

The data come from the [palmerpenguins Python package](https://pypi.org/project/palmerpenguins/), version 0.1.6. It provides the [Palmer Penguins dataset](https://allisonhorst.github.io/palmerpenguins/) as two tables of the same birds, a cleaned one and a raw one. The notebook reads each table from a CSV file:

| File | Size | Used for |
|---|---|---|
| `penguins.csv` | 344 rows, 8 columns | species, sex and body mass |
| `penguins_raw.csv` | 344 rows, 17 columns | nest IDs, study season, breeding stage, and the reasons for missing values |

Dr. Kristen Gorman collected the data near Palmer Station, Antarctica, in 2007–2009, as part of the Palmer Station Long Term Ecological Research programme.

The analysis uses 146 of the 152 Adélie penguins: 73 males and 73 females. The other 6 were excluded because their sex or body mass was not recorded.

## How to run

The CSV files are not included in this repository, but a short script creates them from the package.

1. Install the packages. I used Python 3.12.2 with these versions:

   ```bash
   pip install numpy==1.26.4 pandas==2.2.1 scipy==1.13.0 matplotlib==3.8.4 seaborn==0.13.2 palmerpenguins==0.1.6 notebook
   ```

2. Create the two CSV files by running this Python code in the same folder as `code.ipynb`:

   ```python
   import os
   from palmerpenguins import load_penguins, load_penguins_raw

   os.makedirs("data", exist_ok=True)
   load_penguins().to_csv("data/penguins.csv", index=False)
   load_penguins_raw().to_csv("data/penguins_raw.csv", index=False)
   ```

   The folder should now look like this:

   ```
   penguin-bootstrap/
   ├── code.ipynb
   └── data/
       ├── penguins.csv
       └── penguins_raw.csv
   ```

3. Open `code.ipynb` and run all cells.

The notebook creates a `figures` folder (4 plots) and a `results` folder (4 tables). The random seeds are fixed, so the numbers should match those above.

## Limitations

- The result describes breeding adults at the study nests on Biscoe, Dream and Torgersen islands in 2007–2009. It may not apply to other colonies, years or breeding stages.
- Bird IDs are reused across seasons and islands, so the same bird could appear more than once under different IDs.
- Three seasons are too few to resample, so the interval does not include year-to-year variation.
- The comparison is not causal. It shows that the groups differ, not why.
