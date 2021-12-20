# Table of contents
- [What is Kekos++](#what-is-kekos-++)
- [Project modules](#project-modules)

# What is Kekos++
**Kekos++** is AR technology which allows people to play different sport games (e.g. tennis, ping-pong) anywhere while only needing a mobile phone and our devices with no additional inventory required.

# Build system
We are developing our project in Python, that is why we have to create own [build system](https://github.com/DF5HSE/SE2021Practice/wiki/Build-system) (now it consists of one python script) for automation of some process like testing, linters' checking, etc.

# Project modules
Project will be consists from services on servers and application on device. Application on device will be able to work without network and connection to the server, but if user want to play with other users or do something else, which couldn't be done locally, device application will be communicate with server services. By now services are:
- [user administration service](https://github.com/DF5HSE/SE2021Practice/wiki/User-administration-service). It will help to identify users, when they are playing together and when they want to buy new game in the store, for example.

In the future we will add services:
- games store service. There users could get games (including rule models, graphical models, etc).
- multiplayer service. It is a service, allowing some players synchronize their actions in any game.

Device application will consists of modules:
- graphical engine
- games logical models
- communicator with server