### Sprite Sheet Format
A sprite is composed of one or more layers, each of which has one or more frames. Layers are drawn on top of each other, and a single frame is a single texture: a snapshot of animation, just as when working with sprite sheets. Layers and frames can have additional information to affect their rendering, such as scale, rotation, blending modes and animation speed.

ShiftDrive uses small text files that describe a sprite. Each line of text can hold an instruction, as described below. Empty lines or lines starting with `#` (comments) are ignored. Most instructions expect additional information after the command word, separated by a space.

* `frame` - Adds a frame to the current layer.
  * Should be followed by a string containing the path to this frame's texture. The path is relative to the Textures folder.
  * By convention, the name of a frame should match the text file name with a number before the extension denoting the frame number, starting at zero (`asteroid0.png`, `asteroid1.png`, ...)
* `layer` - Adds a layer to the sprite.
  * This instruction is optional. If a `frame` is added without any layers, an implicit layer is created.
  * If this instruction closes another layer, that closed layer is finalized.
  * The first instance of `layer`, preceding any `frame`, is ignored, but should be there by convention.
* `blend` - Changes the blend mode of the previously added frame.
  * Possible options are: `alpha` for standard alpha blending, `additive` for additive blending, and `half` for [half-additive blending](https://github.com/endless-sky/endless-sky/wiki/BlendingModes#half-additive-blending).
* `wait` - Specifies the time, in seconds, to maintain the previously added frame.
  * Should be followed with a number (use a dot for the decimal separator) that represents the number of seconds to wait.
* `offset` - Specifies an offset into the first frame's wait time.
  * Currently only supports the `random` option, which will randomize the first frame's wait time (only once) upon creation of the sprite.
* `static` - Specifies that this layer has only one frame and will never animate.
  * Technically equivalent to `wait 1.0`, but this is a more formal and explicit way to note that no animation is intentional.
  * Incompatible with `wait`, for obvious reasons.
* `scale` - Specifies a scale factor for this layer.
  * All frames on the currently open layer will be scaled by this scale factor (1.0 is normal, 100%-sized).
  * Should be followed by a number (use a dot for the decimal separator).
* `rotate` - Specifies a rotation speed for this layer, in radians per second.
  * Frames on this layer will rotate by the specified number of radians per second.
  * Should be followed by a number (use a dot for the decimal separator).
