## Introduction

A texture is essentially an image that the GPU can use, and primitives can have bound during draw calls. A `vf::Texture` also owns a customizable sampler that decides how shaders access the image while drawing. Textures must have positive dimensions (0 is not valid), and store images in an RGBA format.

## Images and Bitmaps

### Images

A `vf::Image` stores channel/pixel data as a raw byte array that's ready to be used by textures. `vf::Image::Encoded` represents a compressed byte array, such as PNG / JPG / TGA file data. `vf::Image::Decoded` represents decompressed and serialized RGBA channel data. `vf::Image` can decompress encoded data, peek the extent of a file path (without loading any file data to memory) or decompress it, load decoded data into itself, and provide a view into the decompressed byte array. These objects are entirely CPU-side, they effectively serve as "create info" data for textures.

### Bitmaps

A `vf::Bitmap` is a higher level class that stores its data as a vector of `vf::Rbga` whose contents can be easily manipulated instead, and can produce a `vf::Image` using the stored data via `vf::Bitmap::image()`. Pixels of a bitmap are accessed via 2D indices: `vf::Index2D`. Bitmaps are useful for creating custom images (instead of loading an existing compressed file); however, colour space conversions must be kept in mind: either "linearize" each `vf::Rgba` component, or use a linear swapchain during context creation.

Refer to [Colour Spaces](Colour%20Spaces) for more details.

## Using Textures

Before creating a texture, a `vf::Image` object needs to be populated with the desired channel/pixel data. A `vf::Texture` doesn't store any image data itself, taking a `vf::Image::View` for creating an underlying Vulkan image. Once created, textures can be bound to primitives via `set_texture` member functions. The `vf::Image` data is copied into GPU-visible memory, so it can be discarded after texture creation.

### Texture Lifetime

Since textures are usually reused with multiple primitives, the primitives themselves don't own any texture instances, but instead store a "handle" to the texture. For this reason, **all textures must outlive any primitives storing handles to them**, and ensuring this lifetime invariant is your responsibility.

## Texture Handles

Since storing pointers to textures would break move semantics, primitives store a `Handle<Texture>` wrapper (returned by `vf::Texture::handle()`), which is resilient to the texture itself being moved, as it does not point to the texture itself. But it is a simple data structure and not a "shared pointer" - if the texture gets destroyed, all handles given out by it are immediately invalidated. It is not possible to obtain the texture from its handle.

## Sprite Sheets

`vf::Sprite::Sheet` stores a handle to a static texture atlas, and a flat list of `UvRect`s, each identified and retrievable by its `UvIndex`. `sheet.uv(UvIndex)` will return a default constructed `UvRect` if none have been set, or the one corresponding to `UvIndex{0}` if given an invalid index. Sheets don't own the textures they use, so one source texture can have multiple sprite sheets / sequences embedded in it.

## Atlases

`vf::Atlas` owns a single `vf::Texture` and is capable of blitting / copying images into it at runtime, returning the corresponding texture coordinates (in texture extent space). Each sub-image is blit by moving the "cursor" horizontally, unless there isn't enough space, which causes it to move to the next row, expanding the texture if needed. If the width of a sub-image exceeds the width of the texture, it will be expanded horizontally as well, but the atlas will not retroactively fill up any empty space on the top right after such a width expansion. Atlases offer a `Bulk` class to write multiple sub-images in one GPU queue submission, which is used when writing strings through `vf::Text` etc. For "static" atlases (that don't change at runtime), a single `vf::Texture` + `Sprite::Sheet` is sufficient.

### Fonts and Text

A `vf::Ttf` uses one atlas per font height, blitting glyphs into them as they are encountered for the first time. A `vf::Text` instance is thus restricted to a single font height and tint, but with the benefit of the entire string being rendered in a single draw call. (Another possible approach is to draw each glyph separately.) Much like textures and primitives/shapes, **`Ttf` instances must outlive any `Text` instances that use them**, and entities referencing one will store a `Handle<Ttf>` returned via `ttf.handle()`.

## Texture Create Info

A `vf::Texture` takes this during construction, which determines the following properties:
- `Filtering filtering`: whether colours will be interpolated (linear) or not (nearest) for the fragment shader
- `AddressMode address_mode`: how UV overflows / underflows are sampled
- `ImageFormat format`: whether to interpret the image data as sRGB or linear
