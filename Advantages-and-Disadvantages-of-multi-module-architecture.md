# `Advantages of Multi-Module architecture`
## `Clear separation`
* Each of the module is a library and it can depend on each other. 
* If there is a scenario where one library is not dependent on another, Then they can't access each other.
* Thus instead of adding in terms of separate packages in app-module, By modularising it, we can enforce strict modularity.
* In a large project and big team we can enforce, who works on which project. Thus one person working on one won't affect other modules.

## `Faster build time`
* Using the multi-module we can decrease the build time. When in multi-module each module will use separate threads so build time will decrease since all modules will build independently.
* Since gradle needs to build the module that has been changed, it don't need to build the modules that has not been changed
* Point to note here is that, say there is a root module and it has few child modules, if the root module changes, all the child modules also need to rebuild.
* Support for `instant apps` and `dynamic feature module`
* Using this we can make parts of our app reusable

# `Dis-advantages of Multi-Module architecture`
* Lot of initial code
* Not knowing what problem it will cause