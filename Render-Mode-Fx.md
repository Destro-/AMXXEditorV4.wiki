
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
- ### `kRenderFxNone = 0`  
  **Description**: No special rendering effect. The object is rendered as-is, without any additional animation or visual modification.

  **Use Case**: Default for objects that don’t require any visual effects.

- ### `kRenderFxPulseSlow`  
  **Description**: Causes the object's transparency or brightness to "pulse" slowly, fading in and out over time.

  **Use Case**: Good for creating subtle attention-grabbing effects on objects, such as a slowly pulsating energy field.

- ### `kRenderFxPulseFast`  
  **Description**: Similar to `kRenderFxPulseSlow` but with a faster pulsing speed.

  **Use Case**: Used for objects requiring a more noticeable or urgent pulsing effect, like a blinking light.

- ### `kRenderFxPulseSlowWide`  
  **Description**: A slow pulse effect with a wider range of fade, giving the object a stronger appearance at the peak of the pulse.

  **Use Case**: Useful for larger objects or effects that need a prominent pulsing effect.

- ### `kRenderFxPulseFastWide`  
  **Description**: A fast pulse effect with a wider range, creating a high-impact pulsing effect with rapid, intense changes in brightness or transparency.

  **Use Case**: Ideal for quickly pulsing visual elements that need to stand out, such as emergency lights.

- ### `kRenderFxFadeSlow`  
  **Description**: Causes the object to fade out slowly over time.

  **Use Case**: Commonly used for objects or entities that should disappear gradually, like lingering smoke or magic effects.

- ### `kRenderFxFadeFast`  
  **Description**: Similar to `kRenderFxFadeSlow` but fades out quickly.

  **Use Case**: Used when an object or effect should disappear swiftly, such as a quick smoke puff or spark.

- ### `kRenderFxSolidSlow`  
  **Description**: Slowly makes an object fully solid _(non-transparent)_.

  **Use Case**: Used to introduce objects gradually into the scene.

- ### `kRenderFxSolidFast`  
  **Description**: Quickly makes an object fully solid.

  **Use Case**: Effective for objects that should appear rapidly, like sudden barriers or materializing objects.

- ### `kRenderFxStrobeSlow`  
  **Description**: Applies a slow strobe effect, making the object flicker on and off at a steady pace.

  **Use Case**: Suitable for emergency lighting or low-visibility warning effects.

- ### `kRenderFxStrobeFast`  
  **Description**: A faster strobe effect for high-urgency flickering.

  **Use Case**: Often used for alarm lights or intense warning indicators.

- ### `kRenderFxStrobeFaster`  
  **Description**: An even faster strobe effect, creating a rapid flicker.

  **Use Case**: Commonly used in high-intensity warning systems or chaotic visual effects.

- ### `kRenderFxFlickerSlow`  
  **Description**: Causes the object to flicker slowly, simulating unstable or flickering lighting.

  **Use Case**: Ideal for environmental effects, such as a flickering light bulb or unstable energy source.

- ### `kRenderFxFlickerFast`  
  **Description**: Faster flicker effect to simulate rapid lighting changes.

  **Use Case**: Suitable for effects like malfunctioning electronics or quick environmental flickers.

- ### `kRenderFxNoDissipation`  
  **Description**: Stops the object from fading or dissipating. The object will remain visible without any automatic fade-out.

  **Use Case**: Useful for static effects or persistent entities that should not disappear.

- ### `kRenderFxDistort`  
  **Description**: Adds distortion effects, such as scale, translation, or flickering, to make the object appear wavy or shifting.

  **Use Case**: Often used for energy effects, heat waves, or entities meant to appear unstable.

- ### `kRenderFxHologram`  
  **Description**: A hologram-like effect combining distortion and fading with distance, giving the object a holographic appearance.

  **Use Case**: Ideal for objects that need to appear projected, semi-real, or ghostly.

- ### `kRenderFxDeadPlayer`  
  **Description**: Renders a player entity as dead. The `kRenderAmt` parameter is used to track the player index.

  **Use Case**: Used for representing a player’s corpse or status as deceased in multiplayer settings.

- ### `kRenderFxExplode`  
  **Description**: Causes the object to grow rapidly in scale, simulating an explosion effect.

  **Use Case**: Effective for objects or entities that should appear to explode or burst.

- ### `kRenderFxGlowShell`  
  **Description**: Adds a glowing shell around the object, giving it an aura or outline that emits light.

  **Use Case**: Commonly used for highlighting objects, giving them a magical or radiating effect.

- ### `kRenderFxClampMinScale`  
  **Description**: Prevents a sprite object from scaling below a minimum size, ensuring it remains visible even when far away.

  **Use Case**: Useful for maintaining the visibility of sprites like distant lights.

- ### `kRenderFxLightMultiplier`  
  **Description**: Multiplies the light on the object based on the value in `iuser2`, allowing for dynamic adjustments of brightness.

  **Use Case**: Used to alter brightness based on game context, such as changing ambient light or specific lighting effects.
