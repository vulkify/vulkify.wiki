### Why does everything need a `GfxDevice`?

Because it provides internal access to resources like the GLFW Window, Vulkan device, FreeType library, etc.

### But there can only be one `Context`, why not store the "current" `GfxDevice` internally?

Mainly for these reasons:
1. To explicitly differentiate the initialization of a default constructed / inactive type from an active one
1. Types take a const reference to require a device from the user, which they can only get via `context.device()`, "linking" the two entities (context/device and some resource using it)

### Why is rendering single-threaded?

Vulkan command recording is extremely fast; there will be little to no gains in spinning up a command pool, descriptor pool, and other drawing resources for every ad-hoc client thread. Since the present mode used is FIFO (by default), parallelizing queue submits will only make (waiting for the drawn fence after) the swapchain acquire image step take longer. Use instanced draws, or generate geometry if dynamic UVs are also required, and update their transforms in parallel instead: draw overhead will be insignificant in comparison.
