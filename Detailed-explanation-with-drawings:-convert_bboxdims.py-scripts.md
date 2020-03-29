#### Detailed explanation of bounding box transformations in convert_bboxdims.py
## Scenario 1: crop height > crop width
<p align="center">
<a href="url"><img src="https://github.com/aubricot/computer_vision_with_eol_images/blob/master/object_detection_for_image_cropping/sketches/convert_bboxdims_sketch1.jpg" align="middle" width="700" ></a></p>   

```
# Pad by 5% larger crop dimension (height) to add buffer around detected objects
pad = 0.05 * crop_h0
# Where crop height is greater than crop width and is smaller than image dimensions
if crop_h0 > crop_w0 and crop_h1 <= min(im_height, im_width):
	# Make square by setting crop width equal to crop height
	crop_w0 = crop_h0 
	ymin1 = ymin0 - pad      		
		# X and Y dims not OOB (out of bounds)
		if xmax2 <= im_width and ymax1 <= im_height:
                		xmin2 = xmin1 - 0.5*(crop_h0 - crop_w0) - pad
		# X dims OOB (+), shift cropping box left
		elif xmax2 > im_width and ymax1 <= im_height:
			xmin2 =  xmin1 - (xmax1 - im_width) - pad
		# Y dims OOB (+), shift cropping box down
		elif xmax2 <= im_width and ymax1 > im_height:
			xmin2 = xmin1 - 0.5*(crop_h0 - crop_w0) - pad
			ymin1 = ymin0 - (ymax1 - im_height)
		# X and Y dims OOB (+), shift cropping box down and left
		elif xmax2 > im_width and ymax1 > im_height:
			xmin2 =  xmin1 - (xmax1 - im_width) - pad
			ymin1 = ymin1 - (ymax1 - im_height)

# Where crop height is greater than crop width, but is not within image dimensions
elif crop_h0 > crop_w0 and crop_h1 > min(im_height, im_width):
	# Make square by setting crop dims equal to im_width
	crop_h0 = im_width
	crop_w0 = im_width
		# Make crop y dims equal to image y dims
		ymin2 = 0
		# Center crop x dims 
		xmin1 = xmin0 + 0.5*(crop_h0 - im_width)	

# Where crop height is greater than crop width, but both are larger than image dimensions
elif crop_h0 > crop_w0 and min(crop_h1, crop_w2) > min(im_height, im_width):
	# Do not crop, set values equal to image dimensions
	crop_h0 = im_height
	crop_w0 = im_width
	xmin2 = 0
	ymin1 = 0
```

## Scenario 2: crop width > crop height
<p align="center">
<a href="url"><img src="https://github.com/aubricot/computer_vision_with_eol_images/blob/master/object_detection_for_image_cropping/sketches/convert_bboxdims_sketch2.jpg" align="middle" width="700" ></a></p>   

```
# Pad by 5% larger crop dimension (width) to add buffer around detected objects
pad = 0.05 * crop_w0
# Where crop width is greater than crop height and is smaller than image dimensions
if crop_w0 > crop_h0 and crop_w1 <= min(im_height, im_width):
	# Make square by setting crop width equal to crop height
	crop_h0 = crop_w0 
	xmin1 = xmin0 - pad       		
		# X and Y dims not OOB (out of bounds)
		if ymax2 <= im_height and xmax1 <= im_width:
                		ymin2 = ymin1 - 0.5*(crop_w0 - crop_h0) - pad
		# Y dims OOB (+), shift cropping box down
		elif ymax2 > im_height and xmax1 <= im_width:
			ymin2 =  ymin1 - (ymax1 - im_height) - pad
		# X dims OOB (+), shift cropping box left
		elif ymax2 <= im_height and xmax1 > im_width:
			ymin2 = ymin1 - 0.5*(crop_w0 - crop_h0) - pad
			xmin1 = xmin0 - (xmax1 - im_width)
		# X and Y dims OOB (+), shift cropping box down and left
		elif ymax2 > im_height and xmax1 > im_width:
			ymin2 =  ymin1 - (ymax1 - im_height) - pad
			xmin1 = xmin0 - (xmax1 - im_width)

# Where crop height is greater than crop width, but is not within image dimensions
elif crop_w0 > crop_h0 and crop_w1 > min(im_height, im_width):
	# Make square by setting crop dims equal to im_height
	crop_h0 = im_height
	crop_w0 = im_height
		# Make crop x dims equal to image x dims
		xmin2 = 0
		# Center crop y dims 
		ymin1 = ymin0 + 0.5*(crop_w0 - im_height)	

# Where crop width equals crop height, but both are larger than image dimensions
elif crop_w0 > crop_h0 and min(crop_h1, crop_w2) > min(im_height, im_width):
	# Do not crop, set values equal to image dimensions
	crop_h0 = im_height
	crop_w0 = im_width
	ymin1 = 0
	xmin2 = 0
```

## Scenario 3: crop height == crop width
<p align="center">
<a href="url"><img src="https://github.com/aubricot/computer_vision_with_eol_images/blob/master/object_detection_for_image_cropping/sketches/convert_bboxdims_sketch3.jpg" align="middle" width="700" ></a></p>   


```
# Pad by 5% larger crop dimension (either height or width) to add buffer around detected objects
pad = 0.05 * crop_w0
# Where crop width equals crop height and is smaller than image dimensions
if crop_w0 == crop_h0 and crop_w1 <= min(im_height, im_width):
	xmin1 = xmin0 - pad       		
		# X and Y dims not OOB (out of bounds)
		if ymax1 <= im_height and xmax1 <= im_width:
                		ymin1 = ymin1 - pad
		# Y dims OOB (+), shift cropping box down
		elif ymax1 > im_height and xmax1 <= im_width:
			ymin1 =  ymin1 - (ymax1 - im_height) - pad 
		# X dims OOB (+), shift cropping box left
		elif ymax1 <= im_height and xmax1 > im_width
			ymin1 = ymin1 - pad
			xmin1 = xmin0 - (xmax1 - im_width)
		# X and Y dims OOB (+), shift cropping box down and left
		elif ymax1 > im_height and xmax1 > im_width:
			ymin1 =  ymin1 - (ymax1 - im_height) - pad
			xmin1 = xmin0 - (xmax1 - im_width)	
	
# Where crop width equals crop height, but neither are within image dimensions
else:
	# Do not crop, set values equal to image dimensions
	crop_w0 = im_width
	crop_h0 = im_height
	ymin1 = 0
	xmin2 = 0
```