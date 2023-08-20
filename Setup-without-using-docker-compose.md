### Description:

This page will help you setup the project without docker and storing the artifact files in local SQLite DB. Assuming that by the time you reach this documentation, you have cloned the project to your local

### 1. Install pipenv in your local:

Open a terminal window and run the following command. If you already have pipenv installed then you can skip this step:

    - pip install pipenv
    or
    - pip3 install pipenv


### 2. Install pipenv in your local:

Once you have cloned this repository to your local machine, cd to that directory and run the following command

    - pipenv --python=3.9
    - pipenv shell

This command creates a new virtual environment to install all necessary packages.

if you have anaconda installed in your local and if the above command activates the `base` environment also, then deactivate using following command

    conda deactivate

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

***

Note: The following 3 steps uses docker. You can download docker using the link given in the home page.

### 8. Switch to the terminal window where you deployed the code. Run the following command to start the localstack docker image:

    localstack start -d

### 9. Switch to the terminal window where you deployed the code. Run the following commands to create S3 bucket using localstack. Ensure that you replace <Your name> with actual name.

    awslocal s3api create-bucket --bucket mlflow-artifacts-remote-<Your name> --region us-east-1

### 10. Copy the Input files to localstack S3 bucket:

    awslocal s3 cp data/training_data.csv s3://mlflow-artifacts-remote-<Your name>/training_data/training_data_2022.csv
    awslocal s3 cp data/prediction_data.csv s3://mlflow-artifacts-remote-<Your name>/prediction_data/prediction_data_2022.csv
    

### 11. Create a prefect variable for local environment:

    -- Navigate to http://localhost:4200
    -- On the left side menu, there is a option called (x) Variables. Click on it.
    -- It opens the variable section. Click the '+' button on top of the page
    -- For Name, Enter IS_ENVIRONMENT_LOCAL
    -- For Value, Enter True

*** 

Note: If you cannot install docker then follow the next steps. If you have docker then the following steps are not required. The following steps creates an AWS S3 bucket. Ensure that you have an AWS account.

### 8. Create a new S3 bucket. This bucket will contain all the input files.

    mlflow-artifacts-remote-<Your name>

9. Create an User in your AWS account. Attach AmazonS3FullAccess policy to the user.

10. Create a pair of AWS access keys. Save these keys somewhere safe as they will be required to be setup in your .env file.

### 11. Run the following 2 command in your terminal to load your access keys.

    export AWS_ACCESS_KEY_ID=<generated AWS_ACCESS_KEY>
    export AWS_SECRET_ACCESS_KEY=<generated AWS_ACCESS_SECRET_KEY>

### 11. Once the above 2 commands are run, run the following command to configure your aws profile:

`aws configure`. This command will ask for

    AWS_ACCESS_KEY_ID
    AWS_ACCESS_SECRET_KEY
    region (Enter the region name where you want trying to create the S3 bucket)

This will setup your AWS profile in your local computer.

### 12. Upload the Input files to cloud S3 bucket:

    aws s3 cp data/training_data.csv s3://mlflow-artifacts-remote-<Your name>/training_data/training_data_2022.csv
    aws s3 cp data/prediction_data.csv s3://mlflow-artifacts-remote-<Your name>/prediction_data/prediction_data_2022.csv

### 13. Before you run the pipelines, make sure to create the following folder in root of the project i.e. in ipl-auction-prediction

    preprocessor

***

Once the above steps are completed, you are good to run the pipelines. You can find the explanation about pipelines in orchestration section of wiki.