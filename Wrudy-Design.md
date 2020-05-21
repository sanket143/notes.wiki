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
Exposed api calls to the application