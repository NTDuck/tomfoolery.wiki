### Overview

### Design patterns and Principles
#### 1. GUI version
- The graphical user interface version of the application is currently using Singleton (which is not recommended). The application has a unique instance of a StageManager, which keeps only one stage (window) on the screen, and loads the proper UI (fxml file) for each use case.
- This version follows the MVC pattern, but not strictly. In some occasions a presenter is added for easier implementation or simpler code.
- This version is an implementation of `Clean Architecture`

### Control flow

### ???
- Borrows ideas from **Clean Architecture**, which involves multiple well-known others like DDD, Repository Pattern, Hexagonal/Onion/Layered Architecture, etc.
- DI
- Asynchronous programming
- Reflection

### Tech stack

### Limitations

### Future considerations

### References