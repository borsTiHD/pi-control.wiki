# Starting Development Environment

Setup optional config.  
Create .env file in root (`./pi-control/.env`)
```
DEV_HOST_IP=192.168.2.78 // (optional) - only needed if you want to access over remote (eg. access your raspberry pi)
DEV_PORT_FRONTEND=3000 // (optional) - determines the port for the webpage
DEV_PORT_BACKEND=3001 // (optional) - determines the port for the api server
PORT_PRODUCTION=8800 // (optional) - determines the port for production build
```

Start dev:
```
$ yarn dev
```
