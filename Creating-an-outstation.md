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

Just the same as when we created a channel, we provide a string ID for the logger and a log level. The SlaveStackConfig class provides the outstation with all of its configuration. It tells the outstation how to behave, how to respond to requests, and what features to enable or disable. A description of what each parameter does is provided in the code documentation for the class. The method returns an interface that represents the outstation. It contains sub-interfaces for doing things like loading measurements.

By now you've probably noticed that I haven't described what the _SuccessCommandHandler::Inst()_ call is all about. This parameter is the call back interface that the application must provide to handle control requests from a master. The singleton above simply silently acknowledges all requests. The instance provided by your application will do something more interesting by implementing the **_ICommandHandler_** interface.

```java
// Java
public interface CommandHandler {
   
    CommandStatus select(ControlRelayOutputBlock command, long index, byte sequence);
    CommandStatus select(AnalogOutputInt32 command, long index, byte sequence);

    // .. more signatures follow
}
```

The interface has a method signature for each mode of operation and control type pair. This allows you to individually decide how and what to support in your outstation. It may seem like a lot of work, but just remember that the 4 AnalogOutput types all refer to the **same output**, just with a different variation from the master.

### Why expose the application sequence #?
You may have noticed that the select / operate signatures expose the application sequence number.  This is exposed to the application because DNP3 has some rather annoying restrictions on how outstations must process SelectBeforeOperate control sequences. One requirement is that an OPERATE should only be allowed if it precisely follows a valid SELECT. This is exposed to the user because some outstations may actually want to do some work in response to a select like warm something up in case a valid operate follows. A documentation section will be written in short order that describes the helper classes available to you for implementing standards conformant SBO implementation.