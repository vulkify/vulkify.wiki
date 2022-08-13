## Introduction

Colour space and correction are deep and complex topics, this is an attempt to _heavily_ simplify the information and present only what's relevant to you as a user.

## Linear vs Non-linear

If the intensity of each colour scales linearly with the values used, such a colour space is linear. Eg, if zero intensity (black) is 0.0f, full intensity (white) is 1.0f, half intensity (grey) will be 0.5f. All colour manipulation must be done in linear space, but it isn't used for presentation or storage: one reason for this is that the difference between 0.1f and 0.2f is much more noticeable than 0.8f and 0.9f, thus more precision is needed for the bottom end.

All displays use "gamma correction", transforming a linear space to a non-linear one - usually an sRGB space. Similarly, all image files store their data in non-linear formats. This has two consequences for `vulkify` drawing images to a display:

1. All image file data must be transformed to linear space after loading, OR Vulkan be notified that it is an sRGB image.
1. The underlying swapchain images must use sRGB formats, OR shaders must gamma correct their colour outputs (`vulkify` shaders don't do this).

Note that even if shaders performed manual gamma correction with linear swapchain images, the built-in GPU blending would still be incorrect. Thus it is recommended to use an sRGB swapchain (the default) unless there are specific needs for a linear one. With sRGB swapchains (and also sRGB textures), Vulkan performs conversions to/from linear (for shader inputs/outputs) in the most optimal manner, likely in hardware itself. However, passing custom colours to shaders (via `tint`, vertex RGBA, custom shaders, generated images) will require "uncorrection" since they are _not_ in sRGB space. 

**In short, unless the colours being used are absolutes (red, magenta, etc) and the swapchain is using linear images, call `computed_rgba.linear()` to "uncorrect" the colour so that after auto-correction the shader will receive the original desired colour: `computed_rgba`.**

## Other Resources

- [Guy Davidson - Everything you know about colour is wrong](https://youtu.be/_zQ_uBAHA4A)
- [Bartosz Ciechanowski - Color Spaces](https://ciechanow.ski/color-spaces/)
