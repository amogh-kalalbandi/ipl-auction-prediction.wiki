### Description:

This page will help you setup the project without docker and storing the artifact files in local SQLite DB.

### 1. Install pipenv in your local:

Open a terminal window and run the following command. If you already have pipenv installed then you can skip this step:

    pip install pipenv

### 2. Install pipenv in your local:

Once you have cloned this repository to your local machine, cd to that directory and run the following command

    pipenv shell

This command creates a new virtual environment to install all necessary packages.

### 3. Install all the dependency packages using pipenv:

Once the virtual environment is created and activated, run the following command to install all the python packages:

    pipenv install --system --deploy

### 4. Start the mlflow server in the same directory where you have installed all python packages:

    mlflow server --backend-store-uri=sqlite:///mlflow.db

### 5. Open a new terminal window. cd to the folder where you have cloned the project. Start the prefect worker:

    pipenv shell
    prefect server start

### 6. Open a new terminal window. cd to the folder where you have cloned the project. Start the prefect worker:

    pipenv shell
    prefect worker start -p "job-pool" --type "process"

### 7. Open a new terminal window. cd to the folder where you have cloned the project. Deploy the orchestration code to prefect server:

    pipenv shell
    prefect deploy -n ipl-auction-training && prefect deploy -n ipl-auction-prediction

### 8. Switch to the terminal window where you deployed the code. Run the following command to start the localstack docker image:

    localstack start -d

### 9. Switch to the terminal window where you deployed the code. Run the following commands to create S3 bucket using localstack. Ensure that you replace <Your name> with actual name.

    awslocal s3api create-bucket --bucket mlflow-artifacts-remote-<Your name> --region us-east-1

### 10. Copy the Input files to localstack S3 bucket:

    awslocal s3 cp data/training_data.csv s3://mlflow-artifacts-remote-amogh/training_data/training_data_2022.csv
    awslocal s3 cp data/prediction_data.csv s3://mlflow-artifacts-remote-amogh/prediction_data/prediction_data_2022.csv
    

