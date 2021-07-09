# Developing

## Preperations (one time)

Install NodeJS
```
# install nodejs
$ curl -sL https://deb.nodesource.com/setup_16.x | sudo bash -
$ sudo apt install nodejs

# verify the installation
$ node -v
```

Install yarn
```
# install yarn
$ npm install --global yarn

# verify the installation
$ yarn -v
```

Clone repo
```
$ git clone ...
$ cd pi-control
```

Installing dependencies
```
$ yarn install
```

## Starting Development Environment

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
