# Work plan

Every step is already published, so you can go at your own pace. The only dates to watch are those of the solutions: if you want feedback on your version of a step, send it before its solution comes out.

| Step | Solution |
| --- | --- |
| 1 · A first model | [`00b_a_first_model.ipynb`](00b_a_first_model.ipynb) |
| [2 · Other models](#step-2--other-models) | [`01_other_models.ipynb`](01_other_models.ipynb) |
| [3 · Choosing without the test set](#step-3--choosing-without-the-test-set) | [`02_choosing_without_the_test_set.ipynb`](02_choosing_without_the_test_set.ipynb) |
| [4 · Searching hyperparameters](#step-4--searching-hyperparameters) | Fri 15 Jan |
| [5 · Splitting by time](#step-5--splitting-by-time) | Fri 15 Jan |

Do them in order. Step 3 changed on 29 December, both what it asks and its solution; a notebook that answers the first version is still valid. The next steps come in the second term.

## How to work on a step

1. [Update your fork](https://github.com/avidaldo/ai/blob/main/pia/setup/git_github.md#keeping-your-fork-up-to-date), and create a branch for the step, such as `step-4`.
2. Build what the step asks, until you can tick everything in its *Done when* list. If the step is already solved, its file holds the solution: write your own version in its place.
3. For feedback, [open a pull request](https://github.com/avidaldo/ai/blob/main/pia/setup/git_github.md#contributing-with-a-pull-request) with only that step's files. Say which step it answers and what you are unsure of. It is voluntary.

## Step 2 · Other models

### Why

The first model tried two models, each with its default settings. Other families of models, and other settings of each, may price homes better. Before anything else changes, find out how far the models alone can go with the same four columns.

### You start from

- `00b_a_first_model.ipynb`: yours, or the solution that comes with this step.
- The same listings, columns and test set as the first model: Madrid's listings without the one 415 km from the centre; `built_area_m2`, `bedrooms`, `bathrooms` and `dist_city_centre_km`; `train_test_split(test_size=0.2, random_state=42)`.

### Build

A notebook, `01_other_models.ipynb`, that:

- adds a baseline that knows the area: the median price per square metre of the training listings, times each home's area;
- tries [decision trees](https://github.com/avidaldo/ai/blob/main/saa/supervised-learning/algorithms/tree-based/decision_trees.ipynb) limited in depth, [k-nearest neighbours](https://github.com/avidaldo/ai/blob/main/saa/supervised-learning/algorithms/neighbours/knn.ipynb) (with the columns scaled, inside a pipeline), [random forests](https://github.com/avidaldo/ai/blob/main/saa/supervised-learning/algorithms/tree-based/random_forests.ipynb) and [gradient boosting](https://github.com/avidaldo/ai/blob/main/saa/supervised-learning/algorithms/tree-based/gradient_boosting.ipynb) with [XGBoost](https://github.com/avidaldo/ai/blob/main/saa/supervised-learning/algorithms/tree-based/xgboost.ipynb), each over a range of values of its main hyperparameters wide enough to show where the test error turns up or levels off;
- measures every model by its mean absolute error on the training set and on the test set;
- ends with a table of the best setting of each family, next to the first model's two models and the baseline.

Add to `requirements.txt` the libraries you use that aren't in it yet, such as XGBoost.

### Done when

- [ ] The notebook runs from top to bottom on the table that `build_dataset.py` builds.
- [ ] Every model is measured on the same test set as the first model.
- [ ] For each family, a table shows the training and test errors of each setting, and the text says, from the table's numbers, what changes as the hyperparameter grows.
- [ ] The last table compares the best of each family with the first model's two models and the baseline.

### Pull request (voluntary, for feedback)

Only `01_other_models.ipynb` and, if you changed it, `requirements.txt`.

## Step 3 · Choosing without the test set

### Why

Step 2 chose the best setting of each family, and the best model of all, by their errors on the test set. The test set is there to say how the chosen model will do on homes it has never seen. Once it has been used to choose, does its number still say that? And how else can a model be chosen?

### You start from

- Your notebook of step 2, or its solution, `01_other_models.ipynb`.
- The same listings, columns and test set as the first model.

### Build

A notebook, `02_choosing_without_the_test_set.ipynb`, that:

- chooses among about a dozen of your settings of step 2, the best of each family among them, first with a [validation set](https://github.com/avidaldo/ai/blob/main/saa/supervised-learning/ml-fundamentals/validation_and_model_selection.ipynb#three-sets) taken from the training listings, then with five-fold [cross-validation](https://github.com/avidaldo/ai/blob/main/saa/supervised-learning/ml-fundamentals/validation_and_model_selection.ipynb#cross-validation) on the training listings;
- measures how far to trust the choice made on the validation set: how much higher the winner's error is on homes that played no part in choosing it, and how often another setting does better there. One way is to cut the validation set at random into two halves, choose on one and measure the winner on the other, and average the result over many cuts. This step first asked for this measurement on the test set, which is also valid;
- reports each setting's mean cross-validated error and its spread from one fold to another, then compares the closest settings fold by fold, and says which differences hold in every fold;
- fits the chosen setting on all the training listings and measures it on the test set, once.

### Done when

- [ ] The test set is used once, at the end, for the chosen setting. If you measured the effect of choosing on it too, that is fine.
- [ ] The text says, from a measurement, how optimistic the winner's error is and how often the choice is wrong.
- [ ] The cross-validation table gives each setting's mean error and spread, and the text says which differences between the closest settings hold fold by fold.
- [ ] The notebook runs from top to bottom.

### Pull request (voluntary, for feedback)

Only `02_choosing_without_the_test_set.ipynb`.

## Step 4 · Searching hyperparameters

### Why

You have already tuned hyperparameters by hand: in step 2 you tried several values of each, and in step 3 you chose among about a dozen of the results. Cross-validation compares the settings it is given, and says nothing about those nobody wrote down. scikit-learn can also produce the settings, by combining values or by drawing them at random, and measure each one by cross-validation. Does such a search find something better than your choice of step 3? And is the difference worth the time it takes?

### You start from

- Your notebook of step 3, or its solution, `02_choosing_without_the_test_set.ipynb`.
- The same listings, columns and test set as the first model, and the five folds of step 3: `KFold(n_splits=5, shuffle=True, random_state=42)` on the training listings.

### Build

A notebook, `03_searching_hyperparameters.ipynb`, that:

- searches k-nearest neighbours with [`GridSearchCV`](https://github.com/avidaldo/ai/blob/main/saa/supervised-learning/ml-fundamentals/hyperparameter_search.ipynb#grid-search), over a [pipeline](https://github.com/avidaldo/ai/blob/main/saa/supervised-learning/ml-fundamentals/hyperparameter_search.ipynb#searching-a-pipeline) that includes the scaler: the number of neighbours, combined with at least one more hyperparameter;
- searches random forests or XGBoost with [`RandomizedSearchCV`](https://github.com/avidaldo/ai/blob/main/saa/supervised-learning/ml-fundamentals/hyperparameter_search.ipynb#randomised-search), over at least three hyperparameters at once. Each is drawn from a range that includes the best value found so far, or the library's default if you haven't tried that one yet;
- works out what each search costs before running it: the time to fit one setting and measure it on one fold, times the number of combinations, times the number of folds. If that is [too long for your computer](https://github.com/avidaldo/ai/blob/main/saa/supervised-learning/ml-fundamentals/hyperparameter_search.ipynb#when-cross-validation-is-too-expensive), try fewer combinations, use three folds, or search on a sample of the training listings, and say what you did;
- reads the table of every combination (`cv_results_`), not only the best one: which hyperparameters change the error, which hardly do, and whether the best value of any of them is at the edge of its range. If it is, and the hyperparameter can go further, it searches again in that direction. For the random search, where they all change at once, a figure of the error against each one helps;
- compares the best setting of the two searches with your choice of step 3 fold by fold, both measured on the five folds of step 3 with all the training listings, whatever the search used;
- chooses one of the two from that comparison, and says why. Then it fits it on all the training listings and measures it on the test set, once.

### Done when

- [ ] The scaler is part of the pipeline that is searched.
- [ ] A table or a figure shows the cross-validated error of the combinations tried, and the text says from it which hyperparameters matter.
- [ ] No best value is at the edge of its range, or the text says why the search stopped there.
- [ ] The text says what each search cost, in trainings and in time, how much the best setting of the two improves on the choice of step 3, and whether it does so in every fold.
- [ ] The test set is used once, at the end, for the chosen setting.
- [ ] The notebook runs from top to bottom.

### Pull request (voluntary, for feedback)

Only `03_searching_hyperparameters.ipynb`.

## Step 5 · Splitting by time

### Why

A valuation model is fitted with the listings known on one day, and prices homes that are listed later. Since the first model, the test set has been a fifth of the listings, drawn at random from the whole of 2018. Is the error measured on it the error the model would have in use?

### You start from

- Your notebooks of steps 3 and 4. If you haven't done step 4, the settings of step 3 are enough.
- The same listings, priced from the same four columns. The other columns of the table can help you study the listings, but no model learns from them. One of them, `period`, is the quarter in which each listing was extracted, from `201803`, the first quarter of 2018, to `201812`, the last.

### Build

A notebook, `04_splitting_by_time.ipynb`, that:

- shows how many listings each quarter has, and how the median price per square metre changes from one quarter to the next;
- splits the listings by quarter: the first two to fit, the third to validate and the last one to test. The text says what each part stands for in the life of a model in use ([folds that match the problem](https://github.com/avidaldo/ai/blob/main/saa/supervised-learning/ml-fundamentals/validation_and_model_selection.ipynb#folds-that-match-the-problem), and [the same question](https://github.com/avidaldo/king-county/blob/master/03-temporal_leakage.ipynb) on the house sales of King County, around Seattle);
- chooses again, on the third quarter, among your candidates of step 3 and the best setting of step 4;
- fits the chosen setting on the first three quarters and measures it on the last one, once;
- compares the result with your last choice on the random split, that of step 4 or step 3: whether the same setting is chosen, and how far apart the errors of the setting chosen here are on the two test sets. If it isn't your choice on the random split, fit it and measure it there too;
- looks for the reasons for the difference, if there is one. What could a model learn from the training listings of the random split that it wouldn't know on the day it prices a home ([data leakage](https://github.com/avidaldo/ai/blob/main/saa/supervised-learning/ml-fundamentals/data_leakage.ipynb))? The model also learns from fewer listings in the split by time: find out how much that explains, by fitting on the same number of listings in both splits.

### Done when

- [ ] In the split by time, no model is fitted on listings later than the ones that measure it.
- [ ] The last quarter is used once, at the end, for the chosen setting, apart from the measurements that look for the reasons for the difference.
- [ ] The text says, from the tables' numbers, whether the choice and the error change with the split.
- [ ] The text says how much of the difference, if there is one, the number of listings explains, and tests at least one other possible reason with a measurement on these listings.
- [ ] The notebook runs from top to bottom.

### Pull request (voluntary, for feedback)

Only `04_splitting_by_time.ipynb`.
