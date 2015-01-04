1. Follow Instructions in the README first.
2. Configure project to use jdk1.7:
  1. **Project Settings > Java Compiler > Compiler Compliance Level**: `1.7`
  2. **Project Settings > Java Build Path > Libraries** Remove any existing libraries
  3. **Project Settings > Java Build Path > Libraries > Add Library > JRE System** choose jdk1.7
3. Setup source folders: **Project Settings > Java Build Path > Source Folders**
  1. Remove `src/`
  2. Add `convert/`
4. Build and run as `net.kopeph.convert.Java8to7`.
5. Add `src-7` to the source folder list.
6. Build and run as necessary as `net.kopeph.ld31.LD31`.

Caveats with supporting Java 7
------------------------------
- No API added in Java 8 can be used, the only new feature that is translated are lambda functions.
- Function pointer syntax is not supported.
- Lambdas must use curly brackets
- Lambda arguments *must* match those in the interface's method signature.
- All functional interfaces must reside in `net.kopeph.ld31.spi` in the `src/` folder
- Functional interfaces in the Java API must have a dummy interface located in the concatenation of `net.kopeph.ld31.spi` and the fully qualified interface name (`class.getName()`)
  - For example `Java.lang.Runnable` has a dummy interface located at `net.kopeph.ld31.spi.java.lang.Runnable`
- Every time a lambda is used, the following comment marker must come somewhere before the lambda itself: `//$LAMBDA:InterfaceName` where InterfaceName is:
  - Unqualified if directly inside `net.kopeph.ld31.spi`.
  - Fully qualified if part of the Java API.