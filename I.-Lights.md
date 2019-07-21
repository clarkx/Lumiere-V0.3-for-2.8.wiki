# Lights parameters:
In the <strong>Main</strong> panel, use the dropdown "<strong>Light type</strong>" to change the type of your light. By default, <strong>Softbox</strong> : 

![blender_2019-07-21_15-15-31](https://user-images.githubusercontent.com/10100090/61591733-6fdcde00-abca-11e9-930f-18314df233b5.jpg)

<dl>
<dt>Position : Accurate / Normal / Estimated (Default)</dt> 
<dd>Method used to compute the light position: </dd> 
<ul>

![Reflection_Type](https://user-images.githubusercontent.com/10100090/61591965-20e47800-abcd-11e9-9449-6e43ce8b2142.jpg)

<li><strong>Accurate</strong>   : The light will be positioned accurately so it's reflection will always be under your pointer.</li>
<li><strong>Normal</strong> : The light will be positioned perpendicular to the normal of the face under your pointer.</li>
<li><strong>Estimated</strong> : The light will be positioned always facing the direction from your pointer to the center of the bounding box of the object.</li>
</ul>



## Options :

The blender lamps options and the softbox (mesh light) have some differences : 

| Point/Sun | Spot | Area| Softbox |
|-----------|------|-----|-----------|
|![Point_Sun_Options](https://user-images.githubusercontent.com/10100090/61591942-addb0180-abcc-11e9-94ae-4c2c08e4e0b6.jpg) |  ![Spot_Options](https://user-images.githubusercontent.com/10100090/61591862-e4fce300-abcb-11e9-86f9-d57e02a97fae.jpg) | ![Area_Options](https://user-images.githubusercontent.com/10100090/61591882-1675ae80-abcc-11e9-85d1-a3cd0c5a8c87.jpg) | ![Softbox_Options](https://user-images.githubusercontent.com/10100090/61591835-8d5e7780-abcb-11e9-9b15-717f6dbfe9bf.jpg) |

<dt>Target : object that will always be targeted.</dt>
<dd>This is useful if you want the light to react to only one object and ignore all the others.</dd>

![Target_Option](https://user-images.githubusercontent.com/10100090/61592248-25ab2b00-abd1-11e9-92ad-b93f58e758f5.gif)

<dt>Range :</dt>
<dd>Increase or decrease the distant of your light from the targeted object.</dd> 

<dt>Shape :</dt>
<dd><strong>Area</strong>: Change the shape of the <strong>Area</strong> from square to disk or rectangle or elipse.</dd> 

<dt>Scale xy:</dt>
<dd><strong>Softbox // Area </strong> : Scale your light on the X or Y axis.</dd> 

<dt>Keep ratio:</dt>
<dd><strong>Softbox</strong> : The strength of the light will be adjusted accordingly to the size of your light. Useful for adjusting hard or soft shadows.</dd> 

<dt>Cone size:</dt>
<dd><strong>Spot</strong> : Scale the size of the cone.</dd> 

<dt>Blend:</dt>
<dd><strong>Spot</strong> : Soften the edges of the cone.</dd> 

<dt>Shadow:</dt>
<dd><strong>Point // Sun // Spot</strong> : Soften or harden the shadow of the light.</dd> 

<dl>
<dt>All lights:</dt>
<ul>
<li><strong>Rotation</strong> : Rotation angle around the target on the Z axis.</li>
<li><strong>Tilt</strong> :Rotation angle of the light on it's local Z axis.</li>
<li><strong>Pitch</strong> :Inclination angle of the light around the target.</li>
</ul>

![Rotation_Options](https://user-images.githubusercontent.com/10100090/61593947-6fead700-abe6-11e9-8c43-117ee643db54.gif)

<dt>Round Shape : 0 --> 1</dt>
<dd><strong>Softbox</strong> : Smooth the edges of the <strong>Softbox</strong> to change the shape from square to round.</dd>

<ul>
<li><strong>0</strong> = Square</li>
<li><strong>1</strong> = Round</li>
</ul>
<dt>Segments : 1 --> 100</dt>
<dd><strong>Softbox</strong> : Number of segments to smooth the edges of the <strong>Softbox</strong>.</dd>

<dt>Soft Edges : -inf --> inf -inf --> inf</dt>
<dd><strong>Softbox</strong> : Soften the edges of the reflection of the light. This does not affect the energy, only the reflection.</dd>

<dl>
<dt>Softbox (Reflection only):</dt>
<ul>
<li><strong>Soft Edges</strong> : Global value to soften the edges of the reflection of the light.</li>
<li><strong>Edges</strong> :Outer and inner values to soften the edges of the reflection of the light.</li>
</ul>


![Soft_Edges_Options](https://user-images.githubusercontent.com/10100090/61594824-5babd780-abf0-11e9-8214-07e015ee6fec.gif)