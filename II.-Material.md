# Lights material:
Each icon give you acces to the material option of the light.

![Material_List](https://user-images.githubusercontent.com/10100090/61746819-cf8ae300-ad9c-11e9-8f34-e01678ed17de.jpg)

### Color: ![Material_Color](https://user-images.githubusercontent.com/10100090/61596493-c535e100-ac04-11e9-9047-467610cbfe82.jpg)
![Color_Options](https://user-images.githubusercontent.com/10100090/61596558-8a807880-ac05-11e9-9697-8ce5b45645f8.jpg)
<dl>
<dt>Linear :</dt>
<dd>Gradient apply from left to right.</dd>
<dt>Reflector : Softbox</dt>
<dd>Change the light to a reflector (no emission). This is use in photography for bouncing light in shadow areas. When black, can be use to block light.</dd>
<dt>Color:</dt>
<dd>The base color emitted by the light</dd>
<dt>Spherical:</dt>
<dd>Gradient apply in a spherical shape.</dd>
</dl>


### Texture : ![Material_Texture](https://user-images.githubusercontent.com/10100090/61596715-6b82e600-ac07-11e9-9d08-a9e4fec3907e.jpg)

![Texture_Options](https://user-images.githubusercontent.com/10100090/62415479-7cc9ea80-b62a-11e9-9fb9-c4e23f80ec0e.jpg)

<dl>
<dt>Texture filename : </dt>
<dd>Use an image texture for the reflection or to emit light. Can be useful with an .hdr or .exr texture with exposure value. Open a texture using the folder icon.</dd>
<dt>Scale :</dt>
<dd>Scale the texture.</dd>
<dt>Invert:</dt>
<dd>Invert the color texture. Useful for a black and white texture.</dd>
<dt>Repeat:</dt>
<dd>Defines how the image is extrapolated past the original bounds:</dd>
<ul>
<li><strong>Repeat</strong>: Will repeat the image horizontally and vertically giving tiled-looking result..</li>
<li><strong>Extend</strong>: Will extend the image by repeating pixels on its edges.</li>
<li><strong>Clip</strong>: Clip to the original image size and set all the exterior pixels values to transparent black.</li>
</ul>
<dt>Reflection only:</dt>
<dd>Use this texture only for the reflection (by default). Toggle off to use the texture with the lighting.</dd>
</dl>

### IES: ![Material_IES](https://user-images.githubusercontent.com/10100090/61746930-14af1500-ad9d-11e9-82dd-3c19365332ab.jpg)

![IES_Options](https://user-images.githubusercontent.com/10100090/61747030-50e27580-ad9d-11e9-91e2-5dcfc6251e7a.jpg)

<dl>
<dt>IES filename : </dt>
<dd>Use a IES Photometric file for the reflection or to emit light. Open a IES Photometric file using the folder icon.</dd>
<dt>Scale :</dt>
<dd>Scale the texture.</dd>
<dt>Reflection only:</dt>
<dd>Use this texture only for the reflection (by default). Toggle off to use the texture with the lighting.</dd>
</dl>

### Options: ![Material_Options](https://user-images.githubusercontent.com/10100090/61747126-7ff8e700-ad9d-11e9-951f-2ae08a633a8d.jpg)

![Options](https://user-images.githubusercontent.com/10100090/61747192-a0c13c80-ad9d-11e9-8aa7-83367cb62f25.jpg)

<dl>
<dt>Falloff : </dt>
<dd>Define how light intensity decreases over distance: </dd>
<ul>
<li><strong>Quadratic</strong>: leave strength unmodified if smooth is 0.0 and corresponds to reality.</li>
<li><strong>Linear</strong>   : distance to the light have a slower decrease in intensity.</li>
<li><strong>Constant</strong> : distance to the light have no influence on its intensity.</li>
</ul>
<dt>Smooth : 0.0 --> no smoothing // higher values smooth more.</dt>
<dd>Smooth intensity of light near light sources. This can avoid harsh highlights, and reduce global illumination noise.</dd>
<dt>MIS : Multiple Important Sample</dt>
<dd>This is especially useful on large objects that emit little light compared to other light sources. For example if you mix a large panel ambient light for soft shadows and a tiny panel key light for very harsh shadows, this will result with a lot of noise if the <strong>MIS</strong> is enable on the two lights.</dd> 
</dl>

![MIS_Option](https://user-images.githubusercontent.com/10100090/61969642-50372280-afdb-11e9-905d-a4c3fd538dcf.gif)
 
