- To connect to docker VM: 

ssh -i [YOUR_PATH_TO_PRIVATE_KEY] [YOUR_USERNAME]@35.246.14.12

Docker etcd external IP address: 172.17.0.1

- To connect to Postgres:

From your VM run the following command:
psql -h 35.246.14.12 -p 5432 -U postgres
