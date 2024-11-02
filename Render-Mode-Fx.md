
# Render Mode
- ### `kRenderNormal`  
  **Description**: Standard rendering mode with no transparency effect. The object's colors are rendered directly to the screen without blending with the background.

  **Use Case**: Useful for solid objects that should be fully opaque.

- ### `kRenderTransColor`  
  **Description**: Blends the object’s color with the background using a constant alpha value. The formula used is:
  `c * a + dest * (1 - a)`, where `c` is the object's color, `a` is the alpha value, and `dest` is the background color.

  **Use Case**: Suitable for color-based transparency effects where the entire object fades uniformly based on a single alpha.

- ### `kRenderTransTexture`  
  **Description**: Similar to `kRenderTransColor` but uses the alpha channel of the object's texture to control transparency per pixel. The formula applied is:
  `src * a + dest * (1 - a)`, where `src` is the object's texture color, and `a` varies per pixel according to the texture’s alpha values.

  **Use Case**: Ideal for rendering objects with varying transparency across their surface, such as glass or transparent textures.

- ### `kRenderGlow`  
  **Description**: Renders the object with a glowing effect by blending the object's color with the background color without checking the Z-buffer. This means the object will render on top of everything else, ignoring depth.

  **Use Case**: Perfect for glowing objects that should appear on top of other objects or through walls, such as lights, lasers, or magical effects.

- ### `kRenderTransAlpha`  
  **Description**: Blends the object's color and background using the source's per-pixel alpha values directly:
  `src * srca + dest * (1 - srca)`, where `srca` is the object's texture alpha at each pixel. This method allows each pixel’s transparency to vary based on the texture’s alpha data.

  **Use Case**: Commonly used for objects with gradual transparency changes across their surface, such as shadows or semi-transparent decals.

- ### `kRenderTransAdd`  
  **Description**: Uses an additive blending effect where the object's color values are added directly to the background colors. This creates a brightening effect where higher values result in a stronger additive appearance, useful for special effects.

  **Use Case**: Often used for rendering intense effects like fire, explosions, or bright lights, which require a glowing or "hot" look as they intensify the colors they overlay.

<br>
<br>

# Render FX
- ### `kRenderFxNone`  
  **Description**: No special rendering effect. The object is rendered as-is, without any additional animation or visual modification.

- ### `kRenderFxPulseSlow`  
  **Description**: Causes the object's transparency or brightness to "pulse" slowly, fading in and out over time.

- ### `kRenderFxPulseFast`  
  **Description**: Similar to `kRenderFxPulseSlow` but with a faster pulsing speed.

- ### `kRenderFxPulseSlowWide`  
  **Description**: A slow pulse effect with a wider range of fade, giving the object a stronger appearance at the peak of the pulse.

- ### `kRenderFxPulseFastWide`  
  **Description**: A fast pulse effect with a wider range, creating a high-impact pulsing effect with rapid, intense changes in brightness or transparency.

- ### `kRenderFxFadeSlow`  
  **Description**: Causes the object to fade out slowly over time.

- ### `kRenderFxFadeFast`  
  **Description**: Similar to `kRenderFxFadeSlow` but fades out quickly.

- ### `kRenderFxSolidSlow`  
  **Description**: Slowly makes an object fully solid _(non-transparent)_.

- ### `kRenderFxSolidFast`  
  **Description**: Quickly makes an object fully solid.

- ### `kRenderFxStrobeSlow`  
  **Description**: Applies a slow strobe effect, making the object flicker on and off at a steady pace.

- ### `kRenderFxStrobeFast`  
  **Description**: A faster strobe effect for high-urgency flickering.

- ### `kRenderFxStrobeFaster`  
  **Description**: An even faster strobe effect, creating a rapid flicker.

- ### `kRenderFxFlickerSlow`  
  **Description**: Causes the object to flicker slowly, simulating unstable or flickering lighting.

- ### `kRenderFxFlickerFast`  
  **Description**: Faster flicker effect to simulate rapid lighting changes.

- ### `kRenderFxNoDissipation`  
  **Description**: Stops the object from fading or dissipating. The object will remain visible without any automatic fade-out.

- ### `kRenderFxDistort`  
  **Description**: Adds distortion effects, such as scale, translation, or flickering, to make the object appear wavy or shifting.

- ### `kRenderFxHologram`  
  **Description**: A hologram-like effect combining distortion and fading with distance, giving the object a holographic appearance.

- ### `kRenderFxDeadPlayer`  
  **Description**: Renders a player entity as dead. The `kRenderAmt` parameter is used to track the player index.

- ### `kRenderFxExplode`  
  **Description**: Causes the object to grow rapidly in scale, simulating an explosion effect.

- ### `kRenderFxGlowShell`  
  **Description**: Adds a glowing shell around the object, giving it an aura or outline that emits light.

- ### `kRenderFxClampMinScale`  
  **Description**: Prevents a sprite object from scaling below a minimum size, ensuring it remains visible even when far away.

- ### `kRenderFxLightMultiplier`  
  **Description**: Multiplies the light on the object based on the value in `iuser2`, allowing for dynamic adjustments of brightness.
