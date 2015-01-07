# Memento TimeGate

TimeGate is a [WSGI](http://wsgi.readthedocs.org/en/latest/) server that allows simple implementation of [Memento](http://mementoweb.org) capabilities for web resources having accessible revisions.
TimeGate is a generic server that sits between a Memento client and any type of resource version API to enable easy implementation Datetime negotiation for the resources.
The server manages all the content negotiation logic, from request processing, best memento query and selection to response headers creation.

To make web resources fully Memento compliant, two things need to be done.
- Because the server is generic, a handler must be plugged in to match a specific website.
- The Memento framework requires the add of HTTP headers on the resource's server.

Follow the steps 
### The big picture
The first thing to do is to understand [how the program is structured](https://github.com/mementoweb/timegate/wiki/Architecture).

### Download and install the server
[Download](https://github.com/mementoweb/timegate/releases) the code and install the program. 

### Running the TimeGate
Then try starting the TimeGate server with one of the handler that is already provided.
To run it, there are two possibilities:
- Either execute `uwsgi --http :9999 --wsgi-file core/application.py --master` to start it on `localhost:9999`. Add the option `--pidfile /path/to/file.pid` to store the process ID in a file.
- Or edit the uWSGI configuration in conf/timegate.ini and then execute `uwsgi conf/timegate.ini`

To stop the server:
- Simply use `CTRL+C` if it is running in foreground.
- To use the server in background, store the PID and stop it using `uwsgi --stop /path/to/file.pid`.

### Handler
Once the server is running with a handler that was provided, [edit it or create a new one](https://github.com/mementoweb/timegate/wiki/Handler) to match your website's specifications.

### Memento Headers
The Memento protocol mainly works with HTTP headers. Add now the [required headers](https://github.com/mementoweb/timegate/wiki/HTTP-Response-Headers) to your website's HTTP responses. 

### Configuring the server
Finally, edit the [config.ini](https://github.com/mementoweb/timegate/wiki/Configuration) file to match your server characteristics. 

### Memento compliance
That's it. The basic Memento functionalities are here and your web server is now Memento compliant. See the [wiki page](https://github.com/mementoweb/timegate/wiki/Advanced-Features) for advanced features.