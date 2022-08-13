## Creating a Context

A `vf::Context` owns a platform-specific window, a Vulkan device, and various other core resources. It can be easily created by using a `vf::Builder` instance:

```cpp
auto result =	vf::Builder{}.set_title("vulkify").set_extent({1280, 720}).build();
if (!result) {
  // handle error
}
auto context = std::move(result.value());
// load assets / resources / etc
context.show();
```

By default the window will be hidden and `context.show()` will show it. This allows apps to perform more work before displaying a window (which would appear "hung" until polled).

The next step would be to run a game loop that polls events, updates its state, and draws it, every frame, until the context closes.

```cpp
while (!context.closing()) {
  auto frame = context.frame();
  poll(frame.poll());
  tick(frame.dt());
  render(frame);
}
```

Refer to [Context](Context) for more details.

## Handling Events

A `vf::EventQueue` contains three ordered queues that represent events that occured since the last `vf::Frame::poll()` call:
- `std::span<vf::Event const> events`: window events
- `std::span<std::uint32_t const> scancodes`: keyboard UTF scancodes (useful for displaying text input)
- `std::span<std::string const> file_dropes`: file paths dropped onto the window

`vf::Event` is essentially a wrapper over a union of many possible event types, enumerated via `vf::EventType` (listed in `instance/event_type.hpp`). The wrapper provides a convenient `.get<vf::EventType>()` member function to obtain the corresponding event data.

```cpp
void poll(vf::EventQueue const& event_queue) {
  for (auto const& event : event_queue.events) {
    switch (event.type) {
    case vf::EventType::eClosed: std::cout << "Context closed\n"; break;
    case vf::EventType::eKey: {
      auto const& key = event.get<vf::EventType::eKey>();
      if (key(vf::Key::eW, vf::Action::eRelease, vf::Mod::eCtrl)) { context.close(); }
    }
    default: break;
    }
  }
}
```

## Drawing Shapes

Classes derived from `vf::Shape` (itself derived from `vf::Primitive`) model stateful visual shapes and various properties like `tint()` (colour), `transform()` (screen space transformation), etc. Eg, `vf::QuadShape` models a rectangular quad with customizable dimensions, `vf::CircleShape` models a circle - technically a convex polygon - with a customizable diameter and number of points on it. Being `vf::GfxResource`s, these types can be default constructed (to enable being used as data members without needing to wrap in `std::optional` etc.), but will be inactive until constructed via a constructor that takes a (const reference to) `vf::GfxDevice`, obtainable via `context.device()`. Each concrete shape exposes and owns a customizable `State` data structure that represents the shape's current state, like size / diameter. A concrete shape can be drawn via `frame.draw(shape)`.


```cpp
// construct a quad
auto quad = vf::QuadShape(context, vf::QuadShape::State{.size = {100.0f, 100.0f}}); 
// ...
// update quad properties / state
quad.transform().position = {200.0f, -150.0f};
quad.set_state({.size = {50.0f, 100.0f}});
// draw quad
frame.draw(quad);
```

Refer to [Primitives](Primitives) for more details.

## Using Textures

A `vf::Primitive`, and thus all shapes, support binding a texture for draws. Primitives only store `Handle<Texture>`s (handles to textures) and do not own any `vf::Texture` instances - all textures **must outlive** any primitives storing handles to them! A texture handle is resilient to the texture itself being moved, as it does not "point" to the texture itself; but it is a simple data structure and not a "shared pointer" - if the texture gets destroyed, all handles given out by it are invalidated.

```cpp
auto load_image = [&](char const* path) {
  auto ret = vf::Image{};
  if (!ret.load(path)) {
    // handle error
  }
  return ret;
};
auto texture = vf::Texture(context, load_image("image.png"));

// ...
quad.set_texture(&texture);
```

Refer to [Textures](Textures) for more details.

## Drawing Text

Simliar to textures and primitives, a single `vf::Ttf` font is likely to be used by multiple `vf::Text` instances, thus a text does not own a font, and all fonts **must outlive** all texts that refer to them. Texts are aligned horizontally and vertically centred by default, which can be customized via `set_align(Align)`. Each text instance is constrained to having a single font size and tint.

```cpp
auto load_ttf = [&](char const* path) {
  auto ret = vf::Ttf{context};
  if (!ret.load(path)) {
    // handle error
  }
  return ret;
};
auto ttf = load_ttf("font.ttf");
auto text = vf::Text{context};
text.set_font(&ttf).set_height(40).set_string("Some text");
```

Refer to [Primitives](Primitives) and [Textures](Textures) for more details.

## Principles

- `vulkify` classes conform to RAII: an instance owning any resources will release them when it's destroyed.
- All types support move semantics, most resource-owning types cannot be copied.
- All `Handle<T>`s returned are resilient to the owning object being moved.
- Member functions taking a `not_null<T*>` signal that the type will store the passed address - the stored type must outlive the called type.
- Member functions taking a `Ptr<T>` are like the above, with a `nullptr` argument also being valid.
- Aggregate types are expected to be initialized via aggregate / designated initialization. (They do not offer constructors.)
- `vf::GfxResource`s require a `vf::GfxDevice` to be "activated" (vs default construction): these offer explicit boolean conversions to check that status. 
- `enum class` is a strict enumeration, values outside the defined labels (including `eCOUNT_`) are invalid.
- `enum struct` is a strongly typed integer that models the underyling type (always provided), provided labels function as pre-defined constants.
