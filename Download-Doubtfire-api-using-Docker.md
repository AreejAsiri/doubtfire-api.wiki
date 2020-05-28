# Downloading Doubtfire-api into local machine in MAC OS using Docker

### Prerequisites
Docker downloaded on to your local desktop.

### Steps for creating the image
Step 1: Create a folder in your desired directory and open the terminal pointing at the folder location

Step 2: Clone the Doubtfire-api repository to your created folder using the terminal.
```
$ git clone https://github.com/doubtfire-lms/doubtfire-api
```
All the files will be copied to your new directory with the folder name Doubtfire-api with all of its contents.

Step 3: Open a new terminal at the Doubtfire-api location that been created at the newly-created directory.

Step 4: Now create the image from a Dockerfile using
```
$ docker build -t <image name> .
```
Example: image Name is  doubtfire-api
```
$ docker build -t doubtfire-api .
```
Step 5: Build doubtfire-api image before starting the container
```
$ docker-compose up --build
```

Then Command + t to open new terminal tap

Step 6: set up database tables in the new terminal tap run

```
$ docker-compose exec api bundle exec rake db:setup db:migrate
```
All of the dependencies of Doubtfire-api is going to be downloaded and created into an image.
By this time image and Container will be created for Doubtfire-api

Step 7: Check doubtfire-api is up and running by connecting to the localhost http://localhost:3000/api/docs/. 

You should see all the Doubtfire endpoints, which means the API is running.

Step 8: list image and container 

```
$ docker images ls
```

```
$ docker container ls –all
```
Step 8: stop container and remove container and images created by up

```
$ docker-compose down
```