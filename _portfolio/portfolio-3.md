---
title: "MoistureMate"
excerpt: "MoistureMate is a server (macOS / linux) with client app (iOS / iPadOS / macOS) for storing and viewing humidity and temperature data in your home.<br/><img style='width: 500px;' src='https://raw.githubusercontent.com/Schlaubischlump/MoistureMate-Client/master/Images/Architecture.png'>"
collection: portfolio
---

[![License: GNU Affero General Public license version 3](https://img.shields.io/badge/License-LGPLv3-blue.svg)](https://opensource.org/licenses/lgpl-3.0)
[![License: GNU General Public License version 3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://opensource.org/licenses/gpl-3.0) 

MoistureMate consists of two components. First, a Vapor server written in Swift that provides CRUD operations for temperature and humidity data. It also supports Apple push notifications if a certain threshold value is crossed. Second, a client app for iOS / iPadOS and macOS that retrieves data from the server and displays it inside the app or in widgets.

![](https://raw.githubusercontent.com/Schlaubischlump/MoistureMate-Client/master/Images/Architecture.png) 

For more information on the client check out [this github repository](https://github.com/Schlaubischlump/MoistureMate-Client).
For more information on the server check out [this github repository](https://github.com/Schlaubischlump/MoistureMate-Server).