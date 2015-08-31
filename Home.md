Welcome to the image_resizer wiki!
this helper will help you to resize the image in any location in codeigniter.
**version -- 1.0**

**Install Image Resizer**
at first clone the helper file from this repositery to you project files

`xamp/htdocs/yourprojectname/system/helpers/` folder
after cloning this you need to call it where ever you want to use this library by calling
`$this->load->helper('image');`



# 2. using helper file

it support two main functions:


**make_thumb($filename, $folder)**

this is used to make thumb of your image. The default size for the thumb is 300*200 but it can be customized by differing the size value in the helper file.
`'width' => YOUR_VALUE,`
`'height' => YOUR_VALUE`

it order to use it call the function:
make_thumb_custom("image_name.jpg", 'uploads/name_of_your_folder');



**make_thumb_custom($filename, $folder, $width, $height)**
this is used to make custom thumb size of your image.

it order to use it call the function:
make_thumb_custom("image_name.jpg", 'uploads/name_of_your_folder', desired_width, desired_height);