# Maliva: Using Machine Learning to Rewrite Visualization Queries Under Time Constraints

This tutorial is for setting up a working environment with a PostgreSQL database hosting 15 million NYC Taxi Yellow Trip records and a prototype implementation of the `Maliva` middleware. A user will be able to send any visualization request to Maliva and see the `hinted query` it generates with the performance comparison against the original query.

## 1 Prepare the environment
Follow the [instructions](https://github.com/malivamlvis/maliva/wiki/Option-1-using-an-AWS-EC2-image) to prepare the environment using an AWS EC2 image. Once you finish the steps, you will have an AWS instance with a PostgreSQL hosting 15 million NYC Taxi Yellow Trip records, the codebase under `~\maliva` directory, and Python3 environment with necessary dependencies installed.

PS: For users who are interested in how the environment was built (installing and configuring PostgreSQL, downloading and importing NYC Taxi data, etc.), refer to [preparing environment from scratch](https://github.com/malivamlvis/maliva/wiki/Option-2-building-from-scratch-on-a-RedHat-CentOS-8-machine) for more information.)

## 2 Run `Maliva` prototype

_**Note: To run any of the following scripts, you will need to do these steps first:**_
 - (1) Open a terminal (better use the `screen` or `tmux` tool to open a long-live terminal because some of the steps take hours to finish);
 - (2) Go the codebase: `cd ~\maliva`;
 - (3) Activate the Python 3 virtual environment: `source venv/bin/activate`;
 - (4) Go to the `nyc_15m` folder: `cd nyc_15m`;

### 2.1 [optional] Prepare a random query workload
_**Note: This step will take about 3-4 hours to finish. To save time, the codebase has the results of this step ready. Unless you want to customize it or use a different environment, you can skip this step.**_

_**This step includes 5 substeps:**_
 - (1) Create a sample table (10%) for training the `Approximate-QTE` and another sample table (4%) for online selectivity estimation.
 - (2) Generate 400+ random visualization requests based on the 15 million NYC Taxi data.
 - (3) Label the generated 400+ requests with the running times of the original SQL query and 7 candidate rewritten (by adding `hints`) SQL queries. This result will be used for training the `Approximate-QTE`, for training, and for evaluating the MDP-based query rewriter.
 - (4) Label the online selectivity estimation queries on the sample table (4%) with running times. This will be used for providing cost of estimating rewritten queries in both the training and evaluating process of the MDP-based query rewriter.
 - (5) Collect the estimated selectivities of all 400+ requests' different possible query conditions on both sample tables. The results on the 10% sample table will be used for training the `Approximate-QTE` and the result on 4% sample table will be used for online rewritten query time estimation.

To run this step, use the following script or look into it for more information.
```bash
./prepare_workload.sh
```

### 2.2 [optional] Train the Approximate Query Time Estimator (Approximate-QTE)
_**Note: Again, the codebase has the results of this step ready. You can skip this step.**_

This step will train 7 linear regression models based on the results from 2.1:
 - `sel_nyc_1500k_queries.csv`. This file holds the estimated selectivities of all the 400+ requests' different possible query conditions on the 10% sample table. They are the input of the linear regression models.
 - `labeled_queries.csv`. This file holds the labeled query time for each of the `Rewritten Query (RQ)` with `hints` of all 400+ requests. They are the labeled output of the linear regression models.

To run this step, use the following script or look into it for more information.
```bash
./run_train_query_estimator.sh
```

### 2.3 [optional] Train the MDP-based query generators
_**Note: Again, the codebase has the results of this step ready. You can skip this step.**_

_**We set the time budget as 3 seconds based on the volume of data and the machine configuration.**_

#### 2.3.0 Select requests from the workload and split into 3 subsets: train, validate and test.
This step will select those requests that have at least one rewritten query that meet the 3-second time budget, and then split them into 3 subsets: 1/3 for training, 1/6 for validation and 1/2 for testing.

To run this step, use the following script or look into it for more information.
```bash
./run_select_queries.sh
```

#### 2.3.1 Train the MDP-based query generator using the Accurate-QTE.
This step will train an MDP agent using the following input:
 - `labeled_queries_tb3.0_train.csv`. This file holds the training requests.
 - `labeled_queries_tb3.0_validate.csv`. This file holds the validation requests.
It will use the same training requests to train 5 MDP agents and use the same validation requests to select the best agent that has the highest viable query percentage.

To run this step, use the following script or look into it for more information.
```bash
./run_select_dqn_v0.sh 
```

#### 2.3.2 Train the MDP-based query generator using the Approximate-QTE.
This step will train an MDP agent using the following input:
 - `labeled_queries_tb3.0_train.csv`. This file holds the training requests.
 - `labeled_queries_tb3.0_validate.csv`. This file holds the validation requests.
 - `labeled_sel_nyc_600k_queries.csv`. This file holds the costs of estimating the selectivities of all 400+ requests' different possible query conditions. They will be used as the costs for exploring different rewritten queries while training the MDP agent.
 - `sel_nyc_600k_queries.csv`. This file holds the estimiated selectivities of all 400+ requests' different possible query conditions. They will be used as input to the Approximate-QTE to estimate query time while training the MDP agent.
It will use the same training requests to train 5 MDP agents and use the same validation requests to select the best agent that has the highest viable query percentage.

To run this step, use the following script or look into it for more information.
```bash
./run_select_dqn_v2.sh 
```

### 2.4 Evaluate the MDP-based query generators
#### 2.4.1 Evaluate the MDP-based query generator using the Accurate-QTE.
This step will use the trained MDP agent (`dqn_tb3.0_uc0.04.v0.model`) to generate rewritten queries for each testing request in `labeled_queries_tb3.0_test.csv`. Other files used are similar to those in training.

To run this step, use the following script.
```bash
./run_evaluate_dqn_v0.sh
```
The output is the file `labeled_queries_tb3.0_test_evaluated_uc0.04.v0.csv`.

#### 2.4.2 Evaluate the MDP-based query generator using the Approximate-QTE.
This step will use the trained MDP agent (`dqn_tb3.0_600k.v2.model`) to generate rewritten queries for each testing request in `labeled_queries_tb3.0_test.csv`. Other files used are similar to those in training.

To run this step, use the following script.
```bash
./run_evaluate_dqn_v2.sh
```
The output is the file `labeled_queries_tb3.0_test_evaluated_600k.v2.csv`.

#### 2.4.3 Interprete the testing results.

The output csv files of the evaluation steps above are in the following format:
```bash
qid,    planning_time,    querying_time,    total_time,    win,    plans_tried,    reason
232,    0.2253435452779134,    0.7858486175537109,    1.0111921628316243,    1,    7_1_6,    win
... ...
```
 - `qid` is the unique id of the request.
 - `planning_time` is the time that the MDP agent spends on exploring different rewritten queries.
 - `querying_time` is the real query execution time of the final rewritten query generated by the MDP agent.
 - `total_time` is the sum of the `planning_time` and the `querying_time`.
 - `win` is `1` if the `total_time` is less than the 3-second time budget, or `0` otherwise.
 - `plans_tried` is the sequence of rewritten queries' explored by the MDP agent. The last one is the rewritten query chosen by the MDP agent. For the corresponding rewritten query for a given code (1~7), please see the comments in the `smart_label_queries.py`.
 - `reason` is the reason why the MDP agent failed to generate a viable (win) rewritten query.

### 2.5 Output results comparing the baseline approach and MDP-based approach
 - The baseline approach is the original SQL query generated without any hints, which will purely rely on the PostgreSQL to genenrate an efficient query plan.
 - The MDP-based approach is the rewritten SQL query generated by the corresponding MDP agent by exploring different rewritten queries and then choose one that it thinks should give an efficient plan that can be finished within the given time budget.

#### 2.5.1 Output the comparison results in the metric of `Viable Query Percentage`.
Run the following script,
```bash
./run_output_results.sh
```
The output of the script is the `Viable Query Percentage` of both the baseline approach and the MDP-based approaches (using Accurate-QTE or Approximate-QTE). We vary the number of "Number of Viable Plans" (a viable plan means the corresponding rewritten query can finish within the time budget).

The expected output should look like the following:
```bash
==================================================================================
    Viable Query Percentage on labeled_queries_tb3.0_test_gn[1~4].csv
==================================================================================
----------------------------------------------------------------------------------
    Using Accurate-QTE 
----------------------------------------------------------------------------------
"Number of viable plans",    "Baseline",    "MDP (Accurate-QTE)"
1,    18.75,    75.00
2,    73.91,    100.00
3,    81.82,    100.00
4,    76.92,    100.00


----------------------------------------------------------------------------------
    Using Approximate-QTE 
----------------------------------------------------------------------------------
"Number of viable plans",    "Baseline",    "MDP (Approximate-QTE)"
1,    18.75,    31.25
2,    73.91,    78.26
3,    81.82,    90.91
4,    76.92,    100.00
```

#### 2.5.2 Output the comparison results in the metric of `Average Query Response Time`.
Run the following script,
```bash
./run_output_times.sh
```
The output of the script is the `Average Query Response Time` of both the baseline approach and the MDP-based approaches (using Accurate-QTE or Approximate-QTE). We vary the number of "Number of Viable Plans" (a viable plan means the corresponding rewritten query can finish within the time budget).

The expected output should look like the following:
```bash
==================================================================================
        Time (seconds) on labeled_queries_tb3.0_test_gn[1~4].csv
==================================================================================
----------------------------------------------------------------------------------
    Using Accurate-QTE 
----------------------------------------------------------------------------------
"Number of viable plans",    "Baseline",    "MDP (Accurate-QTE) total",    "MDP (Accurate-QTE) query",    "MDP (Accurate-QTE) plan"
1,  3.43,  2.18,  1.99,  0.19
2,  1.83,  1.58,  1.44,  0.15
3,  1.17,  1.74,  1.61,  0.13
4,  0.68,  1.19,  1.06,  0.13


----------------------------------------------------------------------------------
    Using Approximate-QTE 
----------------------------------------------------------------------------------
"Number of viable plans",    "Baseline",    "MDP (Approximate-QTE) total",    "MDP (Approximate-QTE) query",    "MDP (Approximate-QTE) plan"
1,  3.43,  3.45,  3.20,  0.25
2,  1.83,  1.79,  1.63,  0.17
3,  1.17,  1.33,  1.19,  0.14
4,  0.68,  0.82,  0.72,  0.11
```
