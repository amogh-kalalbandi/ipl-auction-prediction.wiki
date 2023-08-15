Welcome to the ipl-auction-prediction wiki!

### Project Context:

Indian Premiere League (IPL) is the richest cricket league in the world. It's also one of the top 10 richest league in the sporting world. It's a competition played by 10 teams in India for over 3 months. The teams are owned by private entities and movie celebrities. The teams compete fiercely on the ground and also off the ground. The competition first starts off by auctioning the players, the teams buy them according to their team composition and to increase their chances of winning most games at their home ground and eventually the league. The auctions are very interesting where the numbers of a player matters almost all the time. Their past numbers dictate the price they will be sold at the auction. I have picked this as my problem. To predict the price at which the player will be sold based on his stats.

### Problem Statement:

To predict price of players in IPL auctions based on their past stats.


### Requirements:

The following are the basic requirements needed in order setup this project in your local.

1. [Terraform](https://developer.hashicorp.com/terraform/downloads). Download based on your OS.
2. [Docker](https://docs.docker.com/get-docker/)
3. Amazon Web services account with an user.
4. `brew install make`. This will install make on macbooks. You can also install make using **choco** for windows, but I have not used it.
    Based on your linux flavour, you can use the corresponding package manager to install make.


The Documentation is setup as follows:
- [Setup using docker](https://github.com/amogh-kalalbandi/ipl-auction-prediction/wiki/Setup-using-docker): This page contains all the steps to setup the project in your local using docker compose
- [Setup without docker compose](https://github.com/amogh-kalalbandi/ipl-auction-prediction/wiki/Setup-without-using-docker-compose): This page contains all the steps to setup the project in your local without using docker compose
- [Orchestration](https://github.com/amogh-kalalbandi/ipl-auction-prediction/wiki/Orchestration): This page explains the flow of the project and each individual pipelines.
