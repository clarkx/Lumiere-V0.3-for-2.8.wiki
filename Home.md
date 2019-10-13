# <strong><b>_Lumiere_</b></strong>
## Interactive Lighting add-on for Blender cycles.
(Preview : https://www.youtube.com/watch?v=f2FNmVghT3A&list=PLG2jIUa3pBt5z08AOgrznIY_cuZTJSE0M
****

## Installation :
- Download the zip file ready to install directly from this link : https://github.com/clarkx/Lumiere-for-2.81/raw/master/Zip/Lumiere.zip

or

- Click on the "Clone or download" button
- Click on "Download ZIP",
- In the zip file rename the directory "Lumiere-for-2.81-master" to "Lumiere"
- Then rename the zip file "Lumiere-for-2.81-master.zip" "Lumiere.zip".

Then 

- In the blender preferences, click on the "Add-ons" tab then on "Install..." and select the zip file,
- A new tab "Lumiere" should appear.

****

## What is <strong><b>_Lumiere_</b></strong>.
<strong><b>_Lumiere_</b></strong> is an interactive lighting setup. But at the contrary as over add-on, <strong><b>_Lumiere_</b></strong> will position your light based on its reflection from where you click on your model. The interactive part mean that you will not have to deal with the nodes, they will be created automatically, and all the options will be at your disposal in the UI panel.
<dl>
<dt><b>Lumiere</b> can manage :</dt>
<ul>
<li>Point lamp</li>
<li>Sun lamp</li>
<li>Spot lamp</li>
<li>Area lamp</li>
<li>Panel / Softbox (mesh light)</li>
</ul>
<dd>For all this lights, you will be able to use a color or gradient, a texture or IES file, to diffuse or smooth your light to mimic a real softbox or obtain a particular reflection.</dd>


## Create your first light :
<dl>
<dd>Select an object in your scene, then, in the <strong><b><i>Lumiere</i></b></strong> panel, click on <strong>"CREATE"</strong>:</dd>
</dl>

![create_button](https://user-images.githubusercontent.com/10100090/61584018-1086bb80-ab41-11e9-88f1-f4235c330f2a.jpg)

> But... Where is my light ? Nothing happened !


<dl>
<dd>Nothing happened, because you have to tell <strong><b><i>Lumiere</i></b></strong> where to position your new light. You are now in interactive mode, "<strong><b>- Lumiere - </b></strong>" should be written in the bottom of your 3DView. To exit from the interactive mode, use <strong>"Right Click"</strong> or <strong>"Escape"</strong>.</dd>
<dd>Now click on a object to add your light. Your light will be created and positioned automatically based on the angle of the center of the bounding box of the targeted object and will be automatically parented to the targeted object.</dd>

#### Interactive mode : Use the gizmo or the mouse icon to enter the interactive mode.

![Interactive_mode2](https://user-images.githubusercontent.com/10100090/62834526-4144a700-bc4e-11e9-9f02-fcdb97a5c4db.gif)

<dd>In the <strong><b><i>Lumiere</i></b></strong> add-on panel, you will see some standard informations :</dd>

![blender_2019-07-20_23-08-19](https://user-images.githubusercontent.com/10100090/61584143-50e73900-ab43-11e9-9a35-964460ed42a1.jpg)

In the <strong>Outliner</strong>, you will see a new Collection called <strong>Lumiere</strong>. Your light will be added in this new collection:

![blender_2019-07-21_08-23-31](https://user-images.githubusercontent.com/10100090/61587809-f379d900-ab90-11e9-8395-90a9ded715b0.jpg)

