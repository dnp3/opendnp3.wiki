OpenDNP3 uses 100% asynchronous, interrupt based I/O. This means that when the system is idle, no CPU gets used. It also means that there is no trade-off between latency and CPU usage as described below.

Competitor's products are based on an embedded design pattern known as the the [super loop](http://en.wikibooks.org/wiki/Embedded_Systems/Super_Loop_Architecture). Such applications typically have the following structure:

```c
void main()
{
  init();
  while(true)
  {
    check_for_data();
    check_timers();
    delay_for_next_loop(); // trade-off between CPU usage and latency
  }
}
```

While appropriate for some classes of real-time embedded systems, this pattern is **wildly inappropriate** for applications on an operating system. It forces the application developer to make a trade between response latency and CPU usage by deciding how much to wait between each iteration of the loop. It also means the CPU churns while the system is doing nothing at all so that the loop can poll for events.

Operating systems use interrupt handlers to avoid polling. Modern applications are written using interrupt based I/O and events to avoid this needless churn. You should be suspicious of any software written with a super-loop and deployed on an operating system. It's highly inefficient and it certainly won't scale well.
