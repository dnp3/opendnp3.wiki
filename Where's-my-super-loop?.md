Competitor product's architectures are based on an embedded design pattern known as the the [super loop](http://en.wikibooks.org/wiki/Embedded_Systems/Super_Loop_Architecture). When using the pattern on an MCU, an application typically looks like:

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