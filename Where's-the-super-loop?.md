OpenDNP3 uses 100% event based I/O taking advantage of your operating systems interrupt handlers. This means that your CPU doesn't churn while idle and you don't have to make a trade-off between latency and CPU usage.

Competitor product's architectures are based on an embedded design pattern known as the the [super loop](http://en.wikibooks.org/wiki/Embedded_Systems/Super_Loop_Architecture). This style is 35 year-old regression to when microcomputers were first introduced. This style should only be used for the most trivial applications. Such applications typically have the following format:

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

While OK for some classes of embedded systems, this pattern is **wildly inappropriate** for applications on an operating system. It forces the application developer to make a trade between response latency and CPU usage by deciding how much to wait between each iteration of the loop. It also means the CPU churns while the system is doing nothing at all so that the loop can poll for events.

Operating systems use interrupt handlers to avoid polling. Modern applications are written using interrupt based I/O and events to avoid this needless churn. OpenDNP3 uses 100% pure asynchronous I/O so that no such trade-off is required. You get maximum CPU efficiency and minimum latency.