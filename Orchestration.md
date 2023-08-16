## Description:

This project contains 2 pipelines.

-- Training Pipeline

-- Prediction Pipeline

***

### Training Pipeline

This pipeline pulls the input training_data_2021.csv from S3 bucket and trains an xgboost model on it. The parameters for xgboost model is calculated using hyperopt package. You can see the results in the ipl-player-auction-eda/IPL_Model_training.ipynb file. This pipeline can pull files from a given year if in case the user has multiple files of input data. Once the pipeline trains the model, it logs the RMSE and logs the model artifact to S3 bucket. The final step of pipeline is to register the model in the **model registry**. The following is an image of the pipeline and flow of data.

![Training Pipeline](https://github.com/amogh-kalalbandi/ipl-auction-prediction/blob/main/pipeline_images/training_pipeline.png)

-- To run the pipeline, Open `http://localhost:4200`.

-- Navigate to Deployment on the left section

-- Click on pipeline-flow/ipl-auction-training. Click on Run > Quick Run button on top right corner.

-- This will create a flow run. you can track its status on the UI in the same window or in flow runs section in left panel.

***

### Prediction Pipeline

This pipeline pulls the latest model from the model registry. pulls the prediction data from S3 bucket. predict the auction price and generates a CSV file which contains the auction price amount for players present in the prediction_data_2022.csv file.

The pipeline also has a small **monitoring** step. it calculates the prediction percentage value (as a last step) which is the total percentage of predictions which is within the acceptable range. If this range is violated, then it sends out an email to the person whose SMTP creds are setup Email Server Credentials block. The following is an image of the pipeline and flow of data.

![Prediction Pipeline](https://github.com/amogh-kalalbandi/ipl-auction-prediction/blob/main/pipeline_images/prediction_pipeline.png)

-- Make sure you are running this pipeline after you have run the training pipeline.

-- To run the pipeline, Open `http://localhost:4200`.

-- Navigate to Deployment on the left section

-- Click on prediction-flow/ipl-auction-prediction. Click on Run > Quick Run button on top right corner.

-- This will create a flow run. you can track its status on the UI in the same window or in flow runs section in left panel.


***

Once the pipelines run successfully, navigate to `http://localhost:5000` to see the MLFlow client. You will be seeing 2 experiments, one for training the model and other for logging the metrics for monitoring. You can also see the model registry where the trained model is moved to production stage.