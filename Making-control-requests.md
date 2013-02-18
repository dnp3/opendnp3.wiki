**_Controls_** is a term used to refer to commands sent from a master to an outstation. DNP3 provides for a number of control types including **_Control Relay Output Blocks_** (CROB) and integer / floating point encodings for **_AnalogOutputs_**.

CROB is a flexible type for changing a binary state. It can be used to toggle, pulse, or create a digital waveform. Which type of CROB a device supports is device dependent and you'll have to consult your outstation's documentation to know what to send.

AnalogOutputs (aka set-points) represent a discrete integer or continuous floating point output. This could represent the tap position of a transformer, a floating point voltage target, or an integer operating mode enumeration. What set-points do varies from device to device.

Independent of the control type you are requesting, is the mode of operation. DNP3 provdes 3 modes of operation:

* SelectBeforeOperate (SBO) - In this mode, the master sends two separate requests to the outstation with a SELECT function code followed by an OPERATE function code and **identical** data payloads. The outstation responds to each request. The master waits for the select response before operating. This is a safety precaution to avoid erroneous operations. It is somewhat antiquated over today's IP networks, but is still quite common in production.

* DirectOperate (DO) - In this mode, the master sends a single DIRECT_OPERATE request to the outstation and the control is performed immediately. The outstation responds to the request with a status enumeration.

* DirectOperateNoAck (DO no ack) - In this mode, the master sends a single DIRECT_OPERATE_NO_ACK request to the outstation and the control is performed immediately. The outstation does not acknowledge the request and silently performs it or fails it. **This mode of operation is not yet supported by OpenDNP3** as it is uncommon in the field. Support will be provided in a subsequent release.

Application code can **_issue_** a control request using the **_CommandProcessor_** interface provide by the Master interface.

```java
// Java
public interface CommandProcessor {   

    ListenableFuture<CommandStatus> selectAndOperate(ControlRelayOutputBlock command, long index);    
    ....

}
```

This interface has a method signature for every control and operating mode pair. In C++ you provide a callback lambda for the result, and in C# and Java a **_future_** of type CommandStatus is returned. A future is an interface that represents the eventual value of the operation. You may either _synchronously block_ for the result of the operation or _asynchronously listen_. The C# example below issues a CROB using the SBO operation mode and then calls Await() on the future to block the current thread until the control requests is complete:

```csharp
// C#
var crob = new ControlRelayOutputBlock(ControlCode.CC_PULSE, 1, 100, 100), index);
var future = master.GetCommandProcessor().SelectAndOperate(crob);
CommandStatus result = future.Await();                
Console.WriteLine("Result: " + result);
```

Check out the master demo for your language to see the idiomatic way to issue a control request.