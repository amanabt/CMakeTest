# CMakeTest

### Build Instructions
- In a terminal, change directory to project root and create `build` directory
```bash
mkdir build
```

- Change directory to `build`
```bash
cd build
```

- Run
```bash
cmake ..
```

- You should see an output similar to this
```bash
-- The CXX compiler identification is GNU 13.3.0
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Configuring done (0.3s)
-- Generating done (0.0s)
-- Build files have been written to: <project_root>/build
```

- Compile the code by running, not that `j8` flat tells the number of parallel threads to use for compilation
```bash
make -j8 VERBOSE=1
```

- If `make` runs without any errors, an executable named `cmakeTest` should be created, run it with
```bash
./cmakeTest
```
