Competitor product's architectures are based on an embedded design pattern known as the the [super loop](http://en.wikibooks.org/wiki/Embedded_Systems/Super_Loop_Architecture). Such applications typically have the following format:

```c
void main()
{
  init();
  while(true)
  {
    check_for_data();
    check_timers();
    delay_for_next_loop();
  }
}
```

While OK for some classes of embedded systems, this pattern is **wildly inappropriate** for applications on an operating system.