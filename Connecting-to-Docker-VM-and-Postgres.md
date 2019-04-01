- To connect to docker VM: 

ssh -i [YOUR_PATH_TO_PRIVATE_KEY] [YOUR_USERNAME]@35.246.14.12

new:35.246.76.168

- To connect to Postgres:

From your VM run the following command:
psql -h 35.246.14.12 -p 5432 -U postgres
