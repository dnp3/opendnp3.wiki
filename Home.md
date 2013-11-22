Welcome to opendnp3.

There are currently two release branches:

1.1.x is the stable branch.

We won't be adding new features, but we will fix any critical bugs.

2.0.x is the development branch. Changes are happening to the APIs. For a feature roadmap, 
check out the [milestones page](https://github.com/automatak/dnp3/issues/milestones).


Formatting of the code should only be done w/ astyle:

```
astyle -R ./*.h --options=./config/astyle.cfg
astyle -R ./*.cpp --options=./config/astyle.cfg
```