An outstation is a component that communicates with one or more masters via a communication channel. It makes *__measurements__* of the physical world and then sends them to a master upon request (solicited) or on its own accord (unsolicited). Occasionally a master requests that it do something by sending it a *__control__*.  Just like a master, an outstation can be attached to any communication channel that OpenDNP3 supports.

To add a master to a communication channel you call the _AddOutstation_ method on the channel interface:

```cpp
SlaveStackConfig stackConfig;

IOutstation* pOutstation = pChannel->AddOutstation(
  "outstation", 
  LEV_INFO, 
  SuccessCommandHandler::Inst(),
  stackConfig
);
```