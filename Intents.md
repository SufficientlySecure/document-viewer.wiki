## Starting book viewer activity from other Android applications

The following fields should be filled to call Document Viewer's viewer activity: 

* action - ``android.intent.action.VIEW``
* uri - path to the book's file
* packageName - ``org.sufficientlysecure.viewer``
* className - ``org.ebookdroid.ui.viewer.ViewerActivity``

The following extra parameters are supported to customize book viewer: 
<table class="wikitable"><tbody><tr><td style="border: 1px solid #ccc; padding: 5px;">Name</td><td style="border: 1px solid #ccc; padding: 5px;">Type</td><td style="border: 1px solid #ccc; padding: 5px;">Values</td><td style="border: 1px solid #ccc; padding: 5px;">Description</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;">persistent</td><td style="border: 1px solid #ccc; padding: 5px;">Boolean</td><td style="border: 1px solid #ccc; padding: 5px;">true/false</td><td style="border: 1px solid #ccc; padding: 5px;">if true, all book preference changes (including position and zoom level) should be stored in DB</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;">pageIndex</td><td style="border: 1px solid #ccc; padding: 5px;">String</td><td style="border: 1px solid #ccc; padding: 5px;">numberic string</td><td style="border: 1px solid #ccc; padding: 5px;">The page number (started from 0) to be shown</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;">offsetX</td><td style="border: 1px solid #ccc; padding: 5px;">String</td><td style="border: 1px solid #ccc; padding: 5px;">floating string</td><td style="border: 1px solid #ccc; padding: 5px;">The horizontal offset on defined page: [0, 1]</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;">offsetY</td><td style="border: 1px solid #ccc; padding: 5px;">String</td><td style="border: 1px solid #ccc; padding: 5px;">floating string</td><td style="border: 1px solid #ccc; padding: 5px;">The vertical offset on defined page: [0, 1]</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;">viewMode</td><td style="border: 1px solid #ccc; padding: 5px;">String</td><td style="border: 1px solid #ccc; padding: 5px;"> One of the following strings:

* VERTICALL_SCROLL
* HORIZONTAL_SCROLL
* SINGLE_PAGE</td><td style="border: 1px solid #ccc; padding: 5px;"> Defines the book view mode</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;">animationType</td><td style="border: 1px solid #ccc; padding: 5px;">String</td><td style="border: 1px solid #ccc; padding: 5px;"> One of the following strings:

* NONE CURLER
* CURLER_DYNAMIC
* CURLER_NATURAL
* SLIDER
* FADER
* SQUEEZER</td><td style="border: 1px solid #ccc; padding: 5px;"> Defines the animation type for single page mode</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;">pageAlign</td><td style="border: 1px solid #ccc; padding: 5px;">String</td><td style="border: 1px solid #ccc; padding: 5px;"> One of the following strings:

* WIDTH
* HEIGHT
* AUTO</td><td style="border: 1px solid #ccc; padding: 5px;"> Defines the page align type for single page mode</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;">splitPages</td><td style="border: 1px solid #ccc; padding: 5px;">Boolean</td><td style="border: 1px solid #ccc; padding: 5px;">true/false</td><td style="border: 1px solid #ccc; padding: 5px;">if true, wide book pages will be splitted on two ones</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;">cropPages</td><td style="border: 1px solid #ccc; padding: 5px;">Boolean</td><td style="border: 1px solid #ccc; padding: 5px;">true/false</td><td style="border: 1px solid #ccc; padding: 5px;">if true, wide book pages will be cropped</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;">nightMode</td><td style="border: 1px solid #ccc; padding: 5px;">Boolean</td><td style="border: 1px solid #ccc; padding: 5px;">true/false</td><td style="border: 1px solid #ccc; padding: 5px;">if true, the night mode will be switched on</td>