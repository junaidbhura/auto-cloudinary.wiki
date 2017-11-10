#### `cloudinary_url( $identifier, $args )`

Generates a Cloudinary auto-upload URL for an image.

**Parameters**

* **identifier** (integer|string)(required) : Either the ID of the attachment, or a full image URL. If you've entered an image URL, the URL needs to match what you've entered in the Auto Upload Folder field in the [settings](Settings).
* **args** (array)(optional) : Arguments to manipulate the image.

**Example Arguments Array**

```php
array(
	'transform' => array( // Optional. All transformations go here.
		'width'   => 100,
		'height'  => 100,
		'crop'    => 'fill',
		'gravity' => 'face',
	),
	'file_name' => 'dynamic-file-name', // Optional. If you want to use a dynamic file name. Don't use the file extension!
);
```

**Allowed Transformations**

Here's a list of transformations allowed in this plugin. [Click here](https://cloudinary.com/documentation/image_transformations) to see the documentation on the Cloudinary website.

```
angle
aspect_ratio
background
border
crop
color
dpr
duration
effect
end_offset
flags
height
overlay
opacity
quality
radius
start_offset
named_transformation
underlay
video_codec
width
x
y
zoom
audio_codec
audio_frequency
bit_rate
color_space
default_image
delay
density
fetch_format
gravity
prefix
page
video_sampling
```