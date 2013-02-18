**_Controls_** are a term used to refer to commands sent from a master to an outstation. DNP3 provides for a number of control types including **_Control Relay Output Blocks_** (CROB) and integer / floating point encodings for **_AnalogOutputs_**.

CROB is a flexible type for changing a binary state. It can be used to toggle, pulse, or create a digital waveform. Which type of CROB a device supports is device dependent and you'll have to consult your outstation's documentation to know what to send.

AnalogOutputs (aka set-points) represent a discrete integer or continuous floating point output. This could represent the tap position of a transformer, a floating point voltage target, or an integer operating mode enumeration. What set-points do varies widely from device to device.