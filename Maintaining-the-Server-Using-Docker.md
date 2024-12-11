## Getting the container on your machine

> _Prequisite: you must have docker desktop on your machine and open with the setting `Expose daemon on tcp://localhost:2375 without TLS` turned on_

- Run the command: 
```bash
docker pull ghcr.io/ilyasulli/ssh-sharedcart:latest
```

- Ensure the `config.env` file is within the `server\config` file on your local storage of the git repo (the is already in `.gitignore`)

- Run the command: 
```bash
docker run -p 5500:5500 -v [ABSOLUTE_PATH_TO_GIT_FOLDER_ON_LOCAL_MACHINE]\server\config\:/usr/src/sharedcart/server/config/ ghcr.io/ilyasulli/ssh-sharedcart:latest
```
- The server should now be running. (Use liveserver to run the website portion of it)