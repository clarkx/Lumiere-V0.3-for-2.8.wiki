# Environment parameters:

## Definition: 
What's an <strong>environment background</strong> in <strong>Lumiere</strong> ?
<p>
An <strong>environment background</strong> is a world environment that give you the ability to use an image texture for lighting your scene in a realistic way using image based lighting. Think of it as a dome that will surround all your scene and will project light from any direction on 360°. If a realistic image of a landscape with light information (<strong>High Dynamic Range</strong> or <b>HDR</b>) is used, then each pixel will potentially contribute to the lighting of your objects. The sun will have the stronger light information, and will give lot of light and sharp shadows, when the blue sky will contribute to the lighting in a soft way, giving the shadows a nice bluish coloration. 
</p> 
<p>
You can find many free <b>HDR</b> image. For example : 

- [hdrihaven.com](https://hdrihaven.com/)
- [cloud.blender.org](https://cloud.blender.org/p/hdri) (need subscription)
- [www.hdrlabs.com](http://www.hdrlabs.com/sibl/archive.html)
- [www.openfootage.net](http://www.openfootage.net/hdri-panorama/) (check the low-res)
- [hdrmaps.com](http://hdrmaps.com/freebies?price=-)
- [www.ronenbekerman.com](http://www.ronenbekerman.com/10-free-hdri-spherical-skies-maps/)
- [noemotionhdrs.net](http://noemotionhdrs.net/index.html)
</p>
<p>
If an <b>HDR</b> image is recommended, you can use any image in any format known by Blender, but the quality of the lighting will be much lower.
</p>

# Environment parameters:

![Environment](https://user-images.githubusercontent.com/10100090/70075267-b45a9a80-15fc-11ea-9e71-51c36ad5b7b1.jpg)

<p>
By default, the scene will be light by the color. You can choose an image texture by clicking on the folder icon.
</p>


## Options :

![Parameters](https://user-images.githubusercontent.com/10100090/70075306-ce947880-15fc-11ea-98ec-a5f19ca8f21b.jpg)
<p>
By clicking on the wheel icon, you will have access to the following options relevant to the image texture :
</p>

<dl>
<dt>Brightness :</dt>
<dd>Increase the overall brightness of the image.</dd> 
<dt>Contrast :</dt> 
<dd>Make brighter pixels brighter, but keeping the darker pixels dark.</dd> 
<dt>Gamma :</dt>
<dd>Apply an exponential brightness factor to the image.</dd> 
<dt>Hue :</dt>
<dd>Specifies the hue rotation of the image from 0 to 1.</dd>
<dt>Saturation :</dt>
<dd>A saturation of 0 removes hues from the image, resulting in a grayscale image. A shift greater than 1.0 increases saturation.</dd>
<dt>Exposure:</dt>
<dd>Exposure values (EV's) is the overall brightness of the image. Increasing values shift the image value toward the brightest point.</dd>
</dl>