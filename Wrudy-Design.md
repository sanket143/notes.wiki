### **Components**
- **wrurpc**: provides an interface to communicate with other applications
- **worker**: contains definitions of all available mutations for the database
- **reader**: reads database file from the file system
- **encoder**: encrypts the data, the algorithm is yet to be confirmed.
- **decoder**: decrypts the data and makes it available to the parser.
- **dumper**: dumps the data to the database file, perhaps a binary file `.wdb`
- **parser**: takes the content from the reader and put it in the respective data structure

### **Wrudy**
It is minimal and hence fast and asynchronous. For better session management.

**Use cases**
- Session management.

### **API**
Exposed API calls to the application

### **Data Flow**
Both entities, "Application" and "Database" communicate using JSON RPC channel making Wrudy
easier to use with any technologies.

![Wrudy Data Flow](https://raw.githubusercontent.com/sanket143/notes/master/assets/Wrurdy%20Data-Flow.png)

### **Tokio**
Tokio is the fusion of _mio_ and _futures_.
_mio_: cross-platform asnyc I/O

- Futures powered by TCP/UDP/...
- Works on all major platforms, because built on top of mio
- Implementation of an event loop

### **Futures**
- Traits for one value (Future), may values (Stream), or 
pushing value (Sink)
- "oneshot channels" - computing an in-memory value asnychrnously
- "mpsc channels" - like `std::sync::mpsc`
- Integration with crates such as rayon