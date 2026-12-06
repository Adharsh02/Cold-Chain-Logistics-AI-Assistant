# Ingesting Data

- Download dataset from "https://www.kaggle.com/datasets/datasetengineer/logistics-and-supply-chain-dataset"
- Create and EC2 instance > docker container
- docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=FdeEnterprisePass123!"  -p 1433:1433 --name legacy-mssql -d mcr.microsoft.com/mssql/server:2022-latest 
- pip install -r requirements.txt
 
