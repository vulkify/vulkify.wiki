## Introduction

`vulkify` offers a fairly advanced 2D camera and viewport that controls the rect in world space to render to a rect on the viewport. By default the world rect scales with the window extent, keeping objects at their original sizes, ie, larger framebuffers will show "more stuff". It can also be setup to use a fixed size world rect and scale it to the framebuffer extent, while maintaining the aspect ratio (or not, though this is usually undesirable), ie, the amount of stuff visible will remain constant.

## Crop

When scaling a fixed size rect, `vf::Crop` determines whether the aspect ratio is maintained. `eFillMax` scales it such that the smaller dimension fills up the target rect, the larger dimension potentially overflowing outside it. `eFillMin` scales it such that the larger dimension fills up the target rect, with the potential for "empty" space around the smaller dimension. `eNone` does not maintain the aspect ratio: both dimensions are scaled to match the target exactly.

## View

`vf::View` represents the scene / world rect "in view" by a `vf::Camera`, as a union of two possibilities:

1. `set_scale(glm::vec2)` (default, `1.0f`): scales in lock-step with the window/framebuffer extent, sizes and positions of objects on screen do not change
1. `set_extent(Extent, Crop)`: locked to the given `Extent` which is stretched to fill the window/framebuffer via the given `Crop`, sizes and positions of objects change relative to the window/framebuffer

## Viewport

A viewport represents the part of the framebuffer that the `vf::View` will be drawn to, by default all of it. This is specified by a `0-1` normalized `vf::Rect`, with a **top-left origin**. Viewports are useful for drawing to only a part of the window/framebuffer, eg for a minimap or split-screen.

## Camera

`vf::Camera` represents a `view` that describes the world rect, a `viewport` that describes the target viewport, a `position` and an `orientation`, all of which together describe how the world / scene is rendered onto the window/framebuffer. The active camera can be obtained via `vf::Context::camera()` or `vf::Frame::camera()`.

### Scaling Content

For 2D games it is usually desirable to have a fixed world view, regardless of the window / framebuffer extents (which need not necessarily be identical!). This can be achieved by `camera.view.set_extent()`, which will lock the `vf::View` to the passed value. `vf::View::set_scale()` will instead scale the view along with the framebuffer.

## Z Ordering

Opaque objects can be "sorted" by their Z index (`vf::DrawInstance::z_index`) when drawing: the GPU will check the corresponding Z index on the depth buffer before drawing a primitive (and updating the Z index). This can relieve the need to sort drawables into layers before drawing them, but has a couple of caveats:

1. No overdraw: it's not possible to draw over an existing object (unless turning off Z ordering for that draw call)
1. Z ordering does not work for transparent objects: the blending will not be correct as overlapping draws will be skipped

Since most users would expect a `.draw()` call to be on top of everything drawn before, Z ordering is disabled by default. It can be enabled per draw by passing a `vf::RenderState` with `force_z_order` set to `vf::ZOrder::eOn`. It can also be enabled context-wide by setting `vf::InstanceCreateInfo::default_z_order`, or via `vf::Builder::set_default_z_order()`, before creating the context.
