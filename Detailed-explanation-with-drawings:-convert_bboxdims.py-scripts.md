#### Detailed explanation of bounding box transformations in convert_bboxdims.py
## Scenario 1: crop height > crop width
<p align="center">
<a href="url"><img src="https://github.com/aubricot/computer_vision_with_eol_images/blob/master/object_detection_for_image_cropping/images/convert_bboxdims_sketch1.jpg" align="middle" width="700" ></a></p>   

```
    # Optional: Pad by xx% larger crop dimension
    pad = 00 * max(crop_h0, crop_w0)

    # Crop Height > Crop Width
    if crop_h0 > crop_w0:
        # Where padded crop height is within image dimensions
        if (crop_h0 + 2*pad) <= min(im_height, im_width):   
            # Make new crop dimensions square by setting crop height equal to crop width
            crop_h1 = crop_h0 + 2*pad  
            crop_w1 = crop_h1
            # X and Y dims not OOB (out of bounds)
            if (xmax0 + 0.5*(crop_h0 - crop_w0) + pad) <= im_width and \
            (ymax0 + pad) <= im_height:
                xmin2 = xmin0 - 0.5*(crop_h0 - crop_w0) - pad
                ymin1 = ymin0 - pad
            # X dims OOB (+), shift cropping box left
            elif (xmax0 + 0.5*(crop_h0 - crop_w0) + pad) > im_width and \
            (ymax0 + pad) <= im_height:
                xmin1 = 0.5*(im_width - crop_w1)
                ymin1 = ymin0 - pad
            # Y dims OOB (+), shift cropping box down
            elif (xmax0 + 0.5*(crop_h0 - crop_w0) + pad) <= im_width and \
            (ymax0 + pad) > im_height:  
                xmin2 = xmin0 - 0.5*(crop_h0 - crop_w0) - pad
                ymin1 = ymin0 - (ymax0 + pad - im_height)
            # X and Y dims OOB (+), shift cropping box down and left   
            elif (xmax0 + 0.5*(crop_h0 - crop_w0) + pad) > im_width and \
            (ymax0 + pad) > im_height:
                xmin1 = 0.5*(im_width - crop_w1)
                ymin1 = ymin0 - (ymax0 + pad - im_height)  
        # Where padded crop height is not within image dimensions, but un-padded is
        elif (crop_h0 + 2*pad) > min(im_height, im_width) and \
        crop_h0 <= min(im_height, im_width):
            # Make new crop dimensions square by setting crop height equal to smaller image dimension
            crop_h1 = min(im_height, im_width)
            crop_w1 = crop_h1   
            # Center cropping coordinates
            xmin1 = xmin0 - 0.5*(min(im_height, im_width - crop_w0)
            ymin1 = 0
        # Where crop height is not within image dimensions, but padded crop width is
        elif crop_h0 > min(im_height, im_width) and \
            (crop_w0 + 2*pad) <= min(im_height, im_width):    
            # Make new crop dimensions square by setting crop height equal to padded crop width
            crop_w1 = crop_w0 + 2*pad
            crop_h1 = crop_w1  
            # Center crop dimensions
            xmin2 = xmin0 - pad
            ymin1 = ymin0 + 0.5*(crop_h0 - crop_w0) - pad   
        # Where crop height is not within image dimensions, but un-padded crop width is
        elif crop_h0 > min(im_height, im_width) and \
            (crop_w0 + 2*pad) > min(im_height, im_width) and \
            crop_w0 <= min(im_height, im_width):    
            # Make new crop dimensions square by setting crop height equal to smaller image dimension
            crop_w1 = min(im_height, im_width)
            crop_h1 = crop_w1  
            # Center crop dimensions 
            ymin1 = ymin0 + 0.5*(crop_h0 - crop_w1)     
            xmin1 = 0          
        # Where crop height is greater than width, but neither is within than image dimensions
        elif min(crop_h0, crop_w0) > min(im_height, im_width):
            # Do not crop, set values equal to image dimensions
            crop_w1 = im_width
            crop_h1 = im_height 
            ymin1 = 0
            xmin1 = 0 
```

## Scenario 2: crop width > crop height
<p align="center">
<a href="url"><img src="https://github.com/aubricot/computer_vision_with_eol_images/blob/master/object_detection_for_image_cropping/images/convert_bboxdims_sketch2.jpg" align="middle" width="700" ></a></p>   

```
    # Optional: Pad by xx% larger crop dimension
    pad = 00 * max(crop_h0, crop_w0)

    # Crop Width > Crop Height
    elif crop_w0 > crop_h0:
        # Where padded crop width is within image dimensions 
        if (crop_w0 + 2*pad) <= min(im_height, im_width):    
            # Make new crop dimensions square by setting crop height equal to crop width
            crop_w1 = crop_w0 + 2*pad  
            crop_h1 = crop_w1 
            # X and Y dims not OOB (out of bounds)
            if (ymax0 + 0.5*(crop_w0 - crop_h0) + pad) <= im_height and \
            (xmax0 + pad) <= im_width:
                ymin2 = ymin0 - 0.5*(crop_w0 - crop_h0) - pad
                xmin1 = xmin0 - pad
            # X dims OOB (+), shift cropping box left
            elif (ymax0 + 0.5*(crop_w0 - crop_h0) + pad) <= im_height and \
            (xmax0 + pad) > im_width:  
                ymin2 = ymin0 - 0.5*(crop_w0 - crop_h0) - pad
                xmin1 = xmin0 - (xmax0 + pad - im_width)
            # Y dims OOB (+), shift cropping box down
            elif (ymax0 + 0.5*(crop_w0 - crop_h0) + pad) > im_height and \
            (xmax0 + pad) <= im_width:
                ymin1 = 0.5*(im_height - crop_h1)
                xmin1 = xmin0 - pad
            # X and Y dims OOB (+), shift cropping box down and left   
            elif (ymax0 + 0.5*(crop_w0 - crop_h0) + pad) > im_height and \
            (xmax0 + pad) > im_width:
                ymin1 = 0.5*(im_height - crop_h1)
                xmin1 = xmin0 - (xmax0 + pad - im_width)
        # Where padded crop width is not within image dimensions, but un-padded is
        elif (crop_w0 + 2*pad) > min(im_height, im_width) and \
        crop_w0 <= min(im_height, im_width):    
            # Make new crop dimensions square by setting crop height equal to smaller image dimension
            crop_w1 = min(im_height, im_width)
            crop_h1 = crop_w1
            # Center cropping coordinates
            ymin1 = ymin0 - 0.5*(min(im_height, im_width) - crop_h0)
            xmin1 = 0
        # Where crop width is not within image dimensions, but padded crop height is
        elif crop_w0 > min(im_height, im_width) and \
        (crop_h0 + 2*pad) <= min(im_height, im_width):           
            # Make new crop dimensions square by setting crop height equal to crop width
            crop_h1 = crop_h0 + 2*pad
            crop_w1 = crop_h1 
            # Center crop dimensions
            ymin1 = ymin0 - pad
            xmin2 = xmin0 + 0.5*(crop_w0 - crop_h0) - pad 
        # Where crop width is not within image dimensions, but un-padded crop height is
        elif crop_w0 > min(im_height, im_width) and \
        (crop_h0 + 2*pad) > min(im_height, im_width) and \
        crop_h0 <= min(im_height, im_width):           
            # Make new crop dimensions square by setting crop height equal to smaller image dimension
            crop_h1 = min(im_height, im_width)
            crop_w1 = crop_h1 
            # Center crop dimensions
            xmin2 = xmin0 + 0.5*(crop_w0 - crop_h1)
            ymin1 = 0
        # Where crop width is greater than height, but neither is within than image dimensions
        elif min(crop_w0, crop_h0) > min(im_height, im_width):
            # Do not crop, set values equal to image dimensions
            crop_w1 = im_width
            crop_h1 = im_height
            ymin1 = 0
            xmin1 = 0  
```

## Scenario 3: crop height == crop width
<p align="center">
<a href="url"><img src="https://github.com/aubricot/computer_vision_with_eol_images/blob/master/object_detection_for_image_cropping/images/convert_bboxdims_sketch3.jpg" align="middle" width="700" ></a></p>   


```
    # Optional: Pad by xx% larger crop dimension
    pad = 00 * max(crop_h0, crop_w0)

    # Crop Width == Crop Height
    elif crop_w0 == crop_h0: 
        # Where padded crop height/width is within image dimensions
        if (crop_h0 + 2*pad) <= min(im_height, im_width):
            # Make new crop dimensions square by setting crop height equal to crop width 
            crop_h1 = crop_h0 + 2*pad
            crop_w1 = crop_h1 
            # X and Y dims not OOB (out of bounds)
            if (ymax0 + pad) <= im_height and \
            (xmax0 + pad) <= im_width:
                ymin1 = ymin0 - pad
                xmin1 = xmin0 - pad
            # X dims OOB (+), shift cropping box left
            elif (ymax0 + pad) <= im_height and \
            (xmax0 + pad) > im_width:  
                xmin1 = xmin0 - (xmax0 + pad - im_width)
                ymin1 = ymin0 - pad
            # Y dims OOB (+), shift cropping box down
            elif (ymax0 + pad) > im_height and \
            (xmax0 + pad) <= im_width:
                ymin1 = ymin0 - (ymax0 + pad - im_height)
                xmin1 = xmin0 - pad
            # X and Y dims OOB (+), shift cropping box down and left   
            elif (ymax0 + pad) > im_height and \
            (xmax0 + pad) > im_width:
                ymin1 = ymin0 - (ymax0 + pad - im_height)
                xmin1 = xmin0 - (xmax0 + pad - im_width)
        # Where padded crop height/width is not within image dimensions, but un-padded is
        elif (crop_h0 + 2*pad) > min(im_height, im_width) and \
        crop_h0 <= min(im_height, im_width):
            # Make new crop dimensions square by setting crop height equal to smaller image dimension
            crop_w1 = min(im_height, im_width) 
            crop_h1 = min(im_height, im_width) 
            # X and Y dims not OOB (out of bounds)
            if ymax0 <= im_height and \
            xmax0 <= im_width:
                pass
            # X dims OOB (+), shift cropping box left
            elif ymax0 <= im_height and \
            xmax0 > im_width:  
                xmin1 = xmin0 - (xmax0 - im_width)
            # Y dims OOB (+), shift cropping box down
            elif ymax0 > im_height and \
            xmax0 <= im_width:
                ymin1 = ymin0 - (ymax0 - im_height)
            # X and Y dims OOB (+), shift cropping box down and left   
            elif ymax0 > im_height and \
            xmax0 > im_width:
                ymin1 = ymin0 - (ymax0 - im_height)
                xmin1 = xmin0 - (xmax0 - im_width)
```