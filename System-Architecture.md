## Introduction:
In microProxy, **Proxy** and **Viewer**(Perhaps Plugin system in the future) are separated into different process and using [pyzmq](https://github.com/zeromq/pyzmq) to communicate between process.

There are some benefits of separating Proxy and Viewer into different process. 

- **Code Maintainability**: Since the Proxy and Viewer are in two different process, we don't need to maintain the ui specific data structures in the same code base of proxy server. As a result increase the maintainability for this project. 

- **System Stability**: Separating proxy and viewer into different process can also increase the system stability. That is, if the ui code has hang up or crash, the proxy can still work as expected.

- **Flexible UI Implementation**: It will be much more flexible to implement another viewer. Just follow the ```ViewContext``` format and with zmq, you can basically implement Viewer in different ui library and even more, different language. checkout the simple example in https://github.com/mike820324/microProxy-gui.

- **Flexible Viewer Connection**: Since we use the pub/sub pattern of zmq, it is possible to connect multiple viewer into the same proxy server. Moreover, we can open a viewer in another machine and connect to the proxy viewer channel. (Thanks to zmq)

## Overview:

We use the pub/sub pattern of zmq to communicate between proxy and viewer process. The following figure shows an overview of the design.

![ArchitectureOverview](http://i.imgur.com/IEPRZSG.jpg)

Once the proxy process has collected the request and response pair, it will publish the session information to the viewers. The data format will be discussed in [Viewer Channel and Data Format](https://github.com/mike820324/microProxy/wiki/Viewer-Channel-and-Data-Format).