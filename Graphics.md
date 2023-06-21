# Sprites
All assets were drawn in [Krita](https://krita.org/)
# Shaders
## Film Grain
## Menu Title Animation
```
shader_type canvas_item;

uniform sampler2D dissolve_texture : source_color;
uniform float dissolve_value : hint_range(0,1);

void fragment(){
    vec4 main_texture = texture(TEXTURE, UV);
    vec4 noise_texture = texture(dissolve_texture, UV);
    main_texture.a *= floor(dissolve_value + min(1, noise_texture.x));
    COLOR = main_texture;
}```
# UI
## Custom components
### Better Check Button
### Better H Slider
### Carousel Container
### Loading Indicator