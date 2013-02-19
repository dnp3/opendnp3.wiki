Measurement loading also uses **_IDataObserver_**, but in the opposite direction. Instead of receiving measurements, you'll be making the calls. You can obtain this interface from the interface you got when you created your outstation:

```cpp
// C++
IDataObserver* pDataObserver = pOutstation->GetDataObserver();
```

```cpp
Transaction t(pDataObserver); //automatically calls Start()/End()
pDataObserver->Update(Counter(3), 0);
```