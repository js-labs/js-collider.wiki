              JS-Collider
    
                +-----+
          /-----|     |-----\        +---+ 
         /      |     |      <=======|A/C| Session emitters
        /   /---|     |---\   \      +---+ (acceptor/connector)
       /   /    +-----+    \   \
       |   |     <----     |   |
       |   |               |   |
      +-----+             +-----+
      |     |             |     |
      |     |             |     |
      |     |             |     |
      +-----+             +-----+
       |   |               |   |
       |   |     ---->     | S-+--- TCP/IP
       \   \    +-----+    /   /    session
        \   \---|     |---/   /
         \      |     |  S   /
          \-----|     |--+--/
                +-----+  |
                         |
                         |
                       TCP/IP
                       session
    
*JS-Collider* is Java network application framework designed to provide maximum performance and scalability for applications having not to many connections but significant amount of network traffic. The main features are:
* performance and scalability ([read more](Performance))
* simple and flexible API ([read more](API))
* shared memory IPC out-of-the-box (read more)
* plain Java 1.6 (no any unsafe cheating)
