## Introduction

`vf::Frame` owns a `vf::Surface` and offers a `draw(Primitive const&, ...)` API with a couple of overloads, which is what you will call, passing the primitive to draw. `vf::Primitive` is an abstract base class (interface) with just one virtual function: `draw(Surface const&, RenderState const&)`, which is called by the frame. All built-in primitives are located in `vulkify/graphics/primitives/`.

## Transforms

A `vf::Transform` represents a drawable's position, orientation, and scale in 2D space, and can compute the combined 3x3 world transformation matrix. The coordinate system in use is right-handed, with +x going right, +y going up, and the origin at the centre.

>_**Note:** `UvRect` and `View` use slightly different coordinate systems._

## Tints

A tint is simply a `vf::Rgba` colour value that's multiplied to the final fragment shader output. This can be useful to colour entire primitives, but beware of colour space conversions. (See [Colour Spaces](Colour%20Spaces) for more.) Instanced rendering offers one transform and one tint per `vf::DrawInstance`.

## Geometry Buffers

`vf::Geometry` represents a list of `vf::Vertex`s and optional indices, ready to be uploaded to GPU vertex/index buffers. A `vf::GeometryBuffer` represents such a GPU buffer, and is used by all primitives. Unless using meshes, you generally won't interact with these yourself.

## Shapes

Classes derived from `vf::Shape` (itself derived from `vf::Primitive`) model stateful visual shapes and various properties like `tint()` (colour), `transform()` (screen space transformation), etc. Being `vf::GfxResource`s, these types can be default constructed (to enable being used as data members without needing to wrap in `std::optional` etc.), but will be inactive until constructed via a constructor that takes a (const reference to) `vf::GfxDevice`, obtainable via `context.device()`. Each concrete shape exposes and owns a customizable `State` data structure that represents the shape's current state, like size / diameter. A concrete shape can be drawn via `frame.draw(shape)`.

Shapes may offer a "silhouette": a tinted, non-textured, extruded copy of the shape drawn under the main one; these will only be drawn if the extrusion is greater than 0.

## Sprites

`vf::Sprite` models a single quad with a bound texture (isn't drawn if no texture is bound). It can be used with a `vf::Sprite::Sheet` that uses a single texture and one or more `UvRect`s specifying sub-textures within it. By default it will refer to the entire texture.

## Text

`vulkify` uses dynamic font atlases to draw text. Texts are aligned horizontally and vertically centred by default, which can be customized via `set_align(Align)`. Like shapes, texts offer `.transform()` and `.tint()` properties. Each text instance is constrained to having a single font size and tint. This enables rendering text in a single draw call (by using one texture atlas for all glyphs of a particular height).

## Meshes

Possibly the most advanced built-in primitive to use, `vf::InstancedMesh<InstancedMeshStorage>` is a class template that owns a geometry buffer, a texture handle, and an `InstancedMeshStorage`, which only has one constraint: to be convertible to `std::span<vf::DrawInstance const>`. The parameter defaults to `std::vector<vf::DrawInstance>`. `vf::DrawInstance` itself satisfies the constraint, and `vf::Mesh` exploits that to "specialize" an instanced mesh for just one instance. This is the closest equivalent to a "vertex array" in OpenGL / SFML, the main differences being that it is a concrete `vf::Primitive`, and the existence of `vf::Geometry` that wraps `vf::Vertex`s.

Since `vulkify` always uses instanced rendering under the hood, a single `vf::DrawInstance` serves as its own span: `vf::Shape`s only hold one instance each, whereas `vf::InstancedMesh<Storage>` defers that to `Storage`, defaulting to `std::vector<vf::DrawInstance>`.

## Custom Primitives

`vf::Frame::draw(Primitive const&, ...)` is a thin wrapper that in turn calls `primitive.draw(surface, render_state)`. Custom primitives must implement this pure virtual member function, so this section explains how to interface with the surface and render state.

### Surface

A `vf::Surface` is owned by `vf::Frame`, and represents a Vulkan render pass, its framebuffer, and an acquired swapchain image. It offers only one public member function: `draw(Drawable const&, RenderState const&)`, intended for `vf::Primitive`s to use to draw themselves. A single draw call can take one geometry buffer, one bound texture, and any positive number of draw instances (transform + tint), which a single `vf::Drawable` represents and refers to.

### RenderState

`vf::RenderState` is a lightweight data structure that allows for customization of the fixed pipeline state - polgyon mode, topology, and line width (device dependent). Vulkan pipelines and descriptor sets are created on-the-fly, cached, and reused as needed by `vulkify`. Even though it's passed by const reference, feel free to make copies to tweak the params for arbitrary draws.
