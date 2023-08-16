### Description:

The project uses docker containers to setup the services required. The docker has 3 containers which uses the same image. It contains a prefect_server, prefect_worker and mlflow_flow containers.

Steps to setup the project in local:

## 1. Setup the AWS S3 bucket to store model artifacts.

There are 2 ways to setup the S3 bucket.

### Using terraform

You will need 2 s3 buckets if you are setting up using terraform. One bucket to store the terraform state file. Another to store the model artifacts. The reason to have 2 buckets is when you initialise the terraform, the bucket where the state file will be stored needs to be created beforehand.

-- Create a new S3 bucket. I will refer to this as infra bucket.

-- Create an User in your AWS account. Attach [AmazonS3FullAccess](https://us-east-1.console.aws.amazon.com/iamv2/home?region=us-east-2#/policies/details/arn%3Aaws%3Aiam%3A%3Aaws%3Apolicy%2FAmazonS3FullAccess) policy to the user.

-- Create a pair of AWS access keys. Save these keys somewhere safe as they will be required to be setup in your .env file.

-- Run the following 2 command in your terminal to load your access keys.

    export AWS_ACCESS_KEY_ID=<generated AWS_ACCESS_KEY>
    export AWS_SECRET_ACCESS_KEY=<generated AWS_ACCESS_SECRET_KEY>

Once the above 2 commands are run, run the following command to configure your aws profile:

    aws configure

This command will ask for

    AWS_ACCESS_KEY_ID
    AWS_ACCESS_SECRET_KEY
    region (Enter the region name where you want trying to create the S3 bucket)

This will setup your AWS profile in your local computer.


-- In order to setup s3 bucket using terraform, run the following commands in your terminal:

    terraform init

This command initializes the terraform to identify the bucket where the state file is stored. To check what resources will be created run the command `terraform plan`. This will ask for the new AWS S3 bucket name. Enter `player-auction-data` and verify that only one resource will be created. Once verified run the following command:

    terraform apply

Again this command asks you for bucket name for which you need to enter or paste `player-auction-data`.

Once the command finishes, verify whether the buckets are created in your AWS Account in S3 services section.

### Copy input files to S3 bucket

-- Copy the file / Upload the file `data/training_data.csv` to the infra bucket to the following location:

`s3://<infra bucket name>/training_data/training_data_2021.csv`

-- Copy the file / Upload the file `data/prediction_data.csv` to the infra bucket to the following location:

`s3://<infra bucket name>/prediction_data/prediction_data_2022.csv`

***

### Without using terraform

-- Create a new S3 bucket in your AWS account. This bucket will contain all the input files.

    player-auction-data-ipl-auction-prediction

-- Create an User in your AWS account. Attach AmazonS3FullAccess policy to the user.

-- Create a pair of AWS access keys. Save these keys somewhere safe as they will be required to be setup in your .env file.   

-- Run the following 2 command in your terminal to load your access keys.

    export AWS_ACCESS_KEY_ID=<generated AWS_ACCESS_KEY>
    export AWS_SECRET_ACCESS_KEY=<generated AWS_ACCESS_SECRET_KEY>

-- Install awscli in your local:

    pip install awscli

-- Once the above command is run, run the following command to configure your aws profile:
`aws configure`. This command will ask for

    AWS_ACCESS_KEY_ID
    AWS_ACCESS_SECRET_KEY
    region (Enter the region name where you want trying to create the S3 bucket)

This will setup your AWS profile in your local computer.

-- Upload the Input files to cloud S3 bucket:

    aws s3 cp data/training_data.csv s3://player-auction-data-ipl-auction-prediction/training_data/training_data_2022.csv
    aws s3 cp data/prediction_data.csv s3://player-auction-data-ipl-auction-prediction/prediction_data/prediction_data_2022.csv

## 2. Create a .env file inside orchestration folder

Create a new .env file in orchestration folder. Copy the contents of env.example in orchestration folder to your .env file.
Copy the access keys generated in AWS as following and save the file. [PLEASE DO NOT add them env.example and push them to git]

    MLFLOW_TRACKING_URI=http://mlflow_client:5000
    export AWS_ACCESS_KEY_ID=<generated AWS_ACCESS_KEY>
    export AWS_SECRET_ACCESS_KEY=<generated AWS_ACCESS_SECRET_KEY>

## 3. Setup docker containers in local

Verify whether **make** is installed. Once verified, run the following command in your terminal which starts the docker container, pulls all the necessary packages and builds the code.

    make prefect_deploy

This command starts mlflow server, prefect server, prefect worker and deploys the orchestration code to prefect server. It usually takes 2-3 minutes to complete. Once completed, wait for 10 seconds for prefect server to start. Then you can access prefect server at following 

URL:

[prefect server](http://localhost:4200)

The following URL will take you to MLFlow server:

[mlflow server](http://localhost:5000)

Ensure that both the services are up and running.

P.S.: If container fails to start due to following error:

`This deployment configuration references work pool 'job-pool' which does not exist. This means no worker will be able to pick up its 
runs. You can create a work pool in the Prefect UI.`

Run the following 2 commands in your terminal to restart the docker containers:

    make shutdown

This command will stop the docker containers. Then run `make prefect_deploy` to start the project. This will ensure the prefect code is 
deployed to the server.


### Create a new preprocessor folder in the root folder (ipl-auction-prediction)

Create a new folder name `preprocessor` in the root folder of the project i.e. ipl-auction-prediction.

***

   Once the above steps are completed, you are good to run the pipelines. You can find the explanation about pipelines in orchestration section of wiki.


***

If you want to stop the docker containers. Run the following command:

    make shutdown