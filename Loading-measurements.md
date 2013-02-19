Measurement loading also uses **_IDataObserver_**, but in the opposite direction. Instead of receiving measurements, you'll be making the calls. You can obtain this interface from the interface you got when you created your outstation:

```cpp
// C++
IDataObserver* pDataObserver = pOutstation->GetDataObserver();
```

The IDataObserver interface is **_transactional_**. You must call Start() followed by 0 or more calls to Update(x) followed by a call to End(). The outstation will see this data as a batch, and so long as it can put all the measurement data into one fragment, the measurements will be reported to the master as a batch.

In C++ you can use the Transaction helper class. For the design pattern fans among you, this pattern is called the Resource Acquisition Is Initialization ([[RAII | http://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization]]).

```cpp
{
Transaction t(pDataObserver); //automatically calls Start() on contruction
pDataObserver->Update(Counter(3), 0);
} //automatically calls End() on destruction
```