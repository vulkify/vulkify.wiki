### Context

A `vf::Context` owns and manages all resources, including windowing (GLFW) and graphics (Vulkan device, queue, surface, swapchain, etc). There may only be one context active at a time (creation of a duplicate will fail), and all resources are invalidated with it being destroyed. It uses a `vf::Instance` (abstract) to drive the underlying systems, and while a const reference to it may be obtained through the context, its state cannot be changed except by the context itself. A `vf::Builder` instance can be used to customize and create both a context and its instance.

```cpp
auto context = vf::Builder{}/*.[setOptions()...]*/.build();
if (!context) { /* handle error* */ }
// use *context...
```

>_*Note:* `HeadlessInstance` / `InstanceFlag::eHeadless` is designed to use nothing and auto-close after a specified period of time (for automation)._

Most end-user types require an active context (and instance) to be activated themselves, most of which can be default constructed (as inactive). Some low level types may take a const reference to `vf::Vram` in their constructors, which is an opaque type (not exposed outside the library), and can be obtained via `context.vram()`.

By default a `vf::Context` window will be hidden, which can be shown right before starting the game loop:

```cpp
context.show();
while (!context.closing()) {
  auto frame = context.frame();
  // ...
}
```

Within the loop, create a [`vf::Frame`](#Frame) and use it to poll events / draw things.

### Frame

A `vf::Frame` represents both a unit of in-game simulation and a render target to draw to. It can be queried for the events that occurred and the time elapsed since the last frame, and can be used to draw `vf::Primitive`s. 

Drawing can be done on any thread, but the rendering backend is single-threaded (synchronized with a mutex). In short, don't make special efforts to parallelize - or consolidate - `draw()` calls.

```cpp
auto frame = context.frame(clearColour);
for (auto const& event : frame.poll().events) {
  handle(event);
}
tick(frame.dt());
for (Primitive const& p : primitives) {
  frame.draw(p);
}
```

>_*Imporant:* Operations using `vf::Context` / `vf::Frame` are only supported on the "context thread" (in which it was created). Transfer operations (creating textures, fonts, meshes, etc) are truly asynchronous and can be executed as such._
