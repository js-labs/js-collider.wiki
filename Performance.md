Last few years CPU development trend is to increase number of cores, but not the performance of a single core. Applications requiring good performance can not rely on the efficient code only, the code should be scalable.
The main tasks of the network applications usually are:
* read data from socket
* process data
* send data (optionally)

One feature of the Java is that socket operation is quite expensive from the performance point of view. It would be nice if we could scale these operations, and the *JS-Collider* framework is such attempt. Even one TCP/IP session is scaled up to 3 threads: one thread reads socket channel, anonther thread process data, one more thread writes socket channel.

Here is a execution flow of the common network applications approach:

    working thread   +-------------+   +-------------+   +--------------+   +-------------+   +--------------+
    -----------------| wait socket |-->| read socket |-->| process data |-->| read socket |-->| process data |--->
                     +-------------+   +-------------+   +--------------+   +-------------+   +--------------+

and JS-Collider:

    working thread 1 +-------------+   +-------------+   +--------------+   +--------------+
    -----------------| wait socket |-->| read socket |-+>| process data |-+>| process data |---->
                     +-------------+   +-------------+ | +--------------+ | +--------------+
                                                       |                  |
    working thread 2                                   |  +-------------+ |
    ---------------------------------------------------+->| read socket |-+--------------------->
                                                          +-------------+

It gives an opportunity to the data processor start handling next received data block as soon as it finished with a previous one, without spending a time reading socket, but usually does not work well because of threads synchronization. The main distinction of JS-Collider framework is that it widely use atomic states and especially designed lock free containers reducing the synchronization price to the atomic CAS operation. Also there is a specually tuned executor having better latency, throughput and without any object allocation comparing to the JSR-166 executor implementation.

Let's check performance of the JS-Collider framework with probably most popular open source Java network framework (guess it :). Hardware configuration:
- Intel Core i7 920, 2.6 Ghz, 4 cores, hyperthreading
- 6Gb memory
- Windows 7

### Echo throughput
Client connects to the server and sends 100000 messages (500 bytes length) in a batch, receiving messages back in the same time. Server replies message my message back to the client.
![](https://raw.github.com/js-labs/wiki/master/js-collider/images/echo_throughput.png)

