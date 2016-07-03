### Introduction:
This wiki will introduce the command line options and config file so that you can start the project normally.

### Command Line Options:

There are three sub-services in the main binary which are

- **proxy**: Enable the proxy server.
- **tui-viewer**: Open the tui viewer to view the http traffic.
- **console-viewer**: the console viewer to view the http traffic.

Each sub-service has the following options.

#### proxy:

The following are the command line options that you can config with your proxy server.

* --host: specify the proxy host.
* --port: specify the proxy listening port.
* --mode: specify the proxy mode. Currently we have supported two diffenty mode, **socks proxy** and **transparent proxy**.
* --http-port: specify the additional http port.
* --https-port: specify the additional https port.
* --cert-file: specify the certificate file.
* --key-file: specify the private key file.
* --viewer-channel: specify the viewer channel. For example, tcp://*:5580

For example,
```shell
python main.py proxy --host=127.0.0.1 --port=8080 --mode=socks --http-port=5580 5581 5582 --https-port=5583 5584 5585
python main.py proxy --host=127.0.0.1 --port=8080 --mode=transparent
```

#### tui-viewer:

The following are the command line options for tui-viewer service.

* --viewer-channel: specify the viewer channel. For example, tcp://127.0.0.1:5580

For example,
```shell
python main.py tui-viewer --viewer-channel=tcp://192.168.0.1:5581 
```


#### console-viewer:

The following are the command line options for console-viewer service.

* --viewer-channel: specify the viewer channel. For example, tcp://127.0.0.1:5580
* --verbose-level: specify the verbose level for console viewer. By default, the status line will be showed.

For example,
```shell
python main.py console-viewer --viewer-channel=tcp://192.168.0.1:5581 
```

### Configuration File:
Currently, we only support the ini config format. 

The following is an example config file.
```ini
[proxy]
host=127.0.0.1
port=5580
mode=socks
http.port=5581,5582,5583
https.port=5584
certfile=/tmp/cert.crt
keyfile=/tmp/cert.key
viewer.channel=tcp://*:5585

[viewer]
mode=log
viewer.channel=tcp://127.0.0.1:5585
```
