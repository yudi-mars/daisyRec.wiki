# Welcome to the daisyRec wiki!

Here is the tutorial example to instruct you how to use daisyRec.

Make sure that you have already switch to the **dev** branch

## Start the GUI

We just build a simple GUI to automatically generate commands that you might need to tune or run certain algorithms.

Before watching this tutorial, ensure that all requirements 

Firstly, you need to open the console and implement these code successively:
```
>>>cd daisyRec
>>>export FLASK_APP=app_tuner.py
>>>flask run
```

the console will then let you to visit the GUI via such URL(http://127.0.0.1:5000/)




## Examples to run:

<!-- What should I do with daisyRec if I want to reproduce the top-20 result published like *BPR-MF* with ML-1M-10core dataset(When tuning, we fix sample method as uniform method).-->

Taking the following case as an example: if we want to reproduce the top-20 results for *BPR-MF* on ML-1M-10core dataset.


<!--
1. Assume you have already run `data_generator.py` and get `tfo` (time-aware split by ratio method) test dataset, you must get files named `train_ml-1m_10core_tfo.dat`, `test_ml-1m_10core_tfo.dat` in `./experiment_data/`. **This step is essential!**
-->

1. Assume we have already run `data_generator.py` and get the training and test datasets by `tfo` (i.e., time-aware split by ratio method). We should get files named `train_ml-1m_10core_tfo.dat`, `test_ml-1m_10core_tfo.dat` in `./experiment_data/`.

2. The whole procedure contains validation and test. Therefore, we first need to run `hp_tune_pair_mf.py` to get the best parameter settings. Besides, we may change the parameter search space in the `hp_tune_pair_mf.py`. Command to run:

```
python hp_tune_pair_mf.py --dataset=ml-1m --prepro=10core --val_method=tfo --test_method=tfo --topk=20 --loss_type=BPR --sample_method=uniform --gpu=0
```
  <!--Since all reasonable parameter search scope was fixed in the code, there is no need to parse more arguments-->

<!--3. After you finished step 2 and just get the best parameter settings from `tune_log/` or you just wanna reproduce the results provided in paper, you can run the following command to achieve it.-->

3. After finishing step 2, we will get the best paramter settings from `tune_log/`. Then we can run the test code by following the command as below:


```
python run_pair_mf.py --dataset=ml-1m --prepro=10core --test_method=tfo --topk=20 --loss_type=BPR --num_ng=2 --factors=34 --epochs=50 --lr=0.0005 --lamda=0.0016 --sample_method=uniform --gpu=0
```

More details of arguments are available in help message, try:

```
python run_pair_mf.py --help
```

4. Once step 3 terminated, we can obtain the results w.r.t. top-20 from the dynamically generated result file `./res/ml-1m/10core_tfo_pairmf_BPR_uniform.csv`


## More Ranking Results

More ranking results for different methods on different datasets across various settings of top-N (N=1,5,10,20,30) are available in the file of `ranking_results.md`.


## Important Commands

The description of all common parameter settings used by code inside `examples` are listed below:

| Commands      | Description on Commands                         | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Choices&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                                                       | Description on Choices                                       |
| ------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| dataset       | the selected datasets                                        | ml-100k;<br>ml-1m;<br>ml-10m;<br>ml-20m;<br>lastfm;<br>bx;<br>amazon-cloth;<br>amazon-electronic;<br>amazon-book;<br>amazon-music;<br>epinions;<br>yelp;<br>citeulike;<br>netflix | all choices are the names of datasets                          |
| prepro        | the data pre-processing method                              | origin;<br>Ncore                                         | 'origin' means using the raw data; <br>'Ncore' means only preserving users and items that  have interactions more than **N**.  Notice **N** could be any integer value |
|val_method<br>test_method | train-validation splitting;<br>train-test splitting | ufo<br>fo<br>tfo<br>loo<br>tloo<br>cv   | split-by-ratio-with-user-level<br>split-by-ratio<br>time-aware split-by-ratio<br>leave one out<br>time-aware leave one out<br>cross validation (only apply to val_method) |
| topk          | the length of recommendation list                            |                                                              |                                                              |
| test_size     | ratio of test set size                                       |                                                              |                                                              |
| fold_num      | the number of fold used for validation (only apply to 'cv', 'fo'). |                                                              |                                                              |
| cand_num      | the number of candidate items used for ranking             |                                                              |                                                              |
| sample_method | negative sampling method                                     | uniform<br>item-ascd<br>item-desc                      | uniformly sampling;<br>sampling popular items with low rank;<br>sampling popular item with high rank |
| num_ng        | the number of negative samples                               |                                                              |                                                              |

<!--
| Commands      | Description on Commands                                      | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Choices&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                                                       | Description on Choices                                       |
| ------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| dataset       | the selected datasets                                        | ml-100k;<br>ml-1m;<br>ml-10m;<br>ml-20m;<br>lastfm;<br>bx;<br>amazon-cloth;<br>amazon-electronic;<br>amazon-book;<br>amazon-music;<br>epinions;<br>yelp;<br>citeulike;<br>netflix | all choices are the names of datasets                          |
| prepro        | the data pre-processing method                              | origin;<br>Ncore                                         | 'origin' means using the raw data; <br>'Ncore' means only preserving users and items that  have interactions more than **N**.  Notice **N** could be any integer value |
| topk          | the length of recommendation list                            |                                                              |                                                              |
| test_method   | method of training-test data splitting                       | fo<br>tfo<br>loo<br>tloo                              | split by ratio<br>time-aware split by ratio<br>leave one  out<br>time-aware leave one out |
| test_size     | ratio of test set size                                       |                                                              |                                                              |
| val_method    | method of training-validation splitting                      | cv<br>fo<br>tfo<br>tloo<br>loo<br>ufo             | Combine with fold_num => fold_num-CV;<br>combine with fold_num & val_size =>fold_num-Split by  ratio(9:1);<br>Split by ratio with timestamp, combine with val_size => 1-Split by  ratio(9:1);<br>Leave one out with timestamp => 1-Leave one out;<br>Combine with fold_num => fold_num-Leave one out;<br>split by ratio in user level with K-fold; |
| fold_num      | the number of fold used for validation(only  work when 'cv', 'fo' is set). |                                                              |                                                              |
| cand_num      | the number of candidate items used for ranking             |                                                              |              