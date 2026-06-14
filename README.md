# RestFulService

This project was developed in python3.9 and thus we recommend using this version of python or higher. Similar versions would probably work as well.
We have compiled a list of dependencies in *requirements.txt*. 

To run this project run the following sequence of commands: 

```docker-compose down; docker-compose up --build --remove-orphan```

Afterwards there will be a shortener service run on port 5000 and a login service on port 5001. Here are some sample commands. 

Register user: ```curl -d 'user=<user>&password=<password>' http://127.0.0.1:5000/users```

Login: ```curl -d 'user=<user>&password=<password>' http://127.0.0.1:5000/users/login```

Shorten URL ```curl -d 'url=https://google.com' http://127.0.0.1:5000```

Display all shortened URLS ```curl -v http://127.0.0.1:5000```


As for the kubernetes cluster, we are uncertain if the cluster is running properly. Regardless, we provide the cluster configurations in the *\kubernetes* folder.