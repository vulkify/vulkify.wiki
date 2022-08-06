### Why does everything need a `vf::Context`?

Because it owns the active resources like GLFW Window, Vulkan device, queue, surface, swapchain, images, buffers, pipelines, descriptor sets, etc.

### But there can only be one `vf::Context`...

I would rather require dependency injection than use owning globals. :)

### Why is rendering single-threaded?

Vulkan command recording is extremely fast; there will be little to no gains in spinning up a command pool, descriptor pool, and other drawing resources for every ad-hoc client thread. Since the present mode used is FIFO (by default), parallelizing queue submits will only make (waiting for the drawn fence after) the swapchain acquire image step take longer. Used instanced draws / generative geometry if dynamic UVs are also required, and update their transforms in parallel instead: draw overhead will be insignificant in comparison.
