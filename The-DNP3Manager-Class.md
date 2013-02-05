All opendnp3 programs, regardless of how complex they and how many devices they're talking with, will need an instance of the manager class. Here are the simplest possible programs that instantiate a manager instance. The rest of the tutorials will assume you have this basic infrastructure.

```c++
// C++
#include <opendnp3/DNP3Manager.h>
#include <thread>

using namespace opendnp3;

int main(int argc, char* argv[])
{
  DNP3Manager mgr(std::thread::hardware_concurrency());
}
```

```java
// Java
import com.automatak.dnp3.DNP3Manager;
import com.automatak.dnp3.impl.DNP3ManagerFactory;

public class Main {

    public static void main(String[] args)
    {
       DNP3Manager manager = DNP3ManagerFactory.createManager(Runtime.getRuntime().availableProcessors());
       manager.shutdown();
    }
}
```

```C#
// C#
using DNP3.Adapter;
using DNP3.Interface;

class Main 
{
        static void Main(string[] args)
        {
            var mgr = new DNP3Manager(Environment.ProcessorCount);
        }
}
```