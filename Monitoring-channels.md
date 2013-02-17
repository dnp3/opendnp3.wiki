Most of the time your communication channel is open and actively running dnp3 traffic. Sometimes, however, things can go wrong with your network or you have mis-configured your connection. The communication channel interface offers a way to monitor the state of channel. These states are represented by an enumeration:

```cpp
enum ChannelState {
	/// offline and idle
	CS_CLOSED = 0,	
	///trying to open
	CS_OPENING = 1,	
	/// waiting to open
	CS_WAITING = 2,	
	/// open
	CS_OPEN = 3,	
	/// stopped and will never do anything again
	CS_SHUTDOWN = 4	
};
```

The way to do this for each language is idiomatic for each language. C++11 uses lambdas, C# uses delegates, and Java uses a callback interface.



