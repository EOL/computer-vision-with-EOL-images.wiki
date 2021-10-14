#### Detailed explanation of bounding box transformations in make_square_crops function in []_generate_crops_tf2.ipynb files

```
def make_square_crops(df):
    print("Before making square: \n", df.head())
    start_time = time.time()
    df['crop_height'] = round(df['ymax'] - df['ymin'], 1)
    df['crop_width'] = round(df['xmax'] - df['xmin'], 1)
    for i, row in df.iterrows():
        # Define variables for use filtering data through loops below
        crop_h0 = df['crop_height'][i]
        crop_w0 = df['crop_width'][i]
        #print("crop_h0: {}, crop_w0: {}".format(crop_h0, crop_w0))
        pad = percent_pad * max(crop_h0, crop_w0)  
        global im_h, im_w
        im_h = df.im_height[i]
        im_w = df.im_width[i]
        xmin0 = df.xmin[i]
        ymin0 = df.ymin[i]
        xmax0 = df.xmax[i]
        ymax0 = df.ymax[i]

        # Conditions determine how rectangle bounding boxes are made square
        cond1 = crop_h0 > crop_w0 # crop height > width
        cond2 = crop_h0 < crop_w0 # crop width > height
        cond3 = crop_h0 == crop_w0 # crop height = width (already square)
        
        [continued in code blocks below for each condition]
```

## Condition 1: crop height > crop width
<p align="center">
<a href="url"><img src="https://github.com/aubricot/computer_vision_with_eol_images/blob/master/object_detection_for_image_cropping/images/convert_bboxdims_sketch1.jpg" align="middle" width="700" ></a></p>   

```
        # Conditions determine how rectangle bounding boxes are made square
        cond1 = crop_h0 > crop_w0
        # Crop Height > Crop Width
        if cond1:
            lg_sq = make_large_square(crop_h0)
            lg_padded_sq = add_padding(lg_sq)
            sm_sq = make_small_square(crop_w0)
            sm_padded_sq = add_padding(sm_sq)

            # Where padded crop height is within image dimensions
            if are_dims_oob(lg_padded_sq) is False:
                # Make new crop dims equal to large padded square dims
                df.crop_width[i] = df.crop_height[i] = crop_h1 = lg_padded_sq  
                # Center position of new crop dims (adjust xmin, ymin)
                df.xmin[i], df.ymin[i] = center_coords(xmin0, ymin0, crop_w0, crop_h1, im_w, im_h, pad)

            # Where unpadded crop height is within image dimensions
            elif (are_dims_oob(lg_padded_sq) is False) and (are_dims_oob(lg_sq) is True):
                # Make new crop dims equal to large padded square dims
                df.crop_width[i] = df.crop_height[i] = crop_h1 = lg_sq  
                # Center position of new crop dims (adjust xmin, ymin)
                df.xmin[i] = xmin0 - 0.5*(min(im_h, im_w) - crop_w0)
                df.ymin[i] = 0

            # Where padded crop width is within image dimensions
            elif (are_dims_oob(lg_sq) is False) and (are_dims_oob(sm_padded_sq) is True):
                # Make new crop dimensions equal to small padded square dims
                df.crop_width[i] = df.crop_height[i] = crop_w1 = sm_padded_sq
                # Center position of new crop dims (adjust xmin, ymin)
                df.xmin[i] = xmin0 - 0.5*pad
                df.ymin[i] = ymin0 + 0.5*(crop_h0 - crop_w0) - pad   

            # Where unpadded crop width is within image dimensions
            elif (are_dims_oob(sm_padded_sq) is False) and (are_dims_oob(sm_sq) is True):
                # Make new crop dimensions equal to small padded square dims
                df.crop_width[i] = df.crop_height[i] = crop_w1 = sm_sq

            # Where crop width and height are both OOB
            elif are_dims_oob(sm_sq) is False:
                # Do not crop, set values equal to image dimensions
                df.crop_height[i] = crop_h1 = im_h 
                df.ymin[i] = 0
                df.xmin[i] = 0   
```

## Scenario 2: crop width > crop height
<p align="center">
<a href="url"><img src="https://github.com/aubricot/computer_vision_with_eol_images/blob/master/object_detection_for_image_cropping/images/convert_bboxdims_sketch2.jpg" align="middle" width="700" ></a></p>   

```
        # Conditions determine how rectangle bounding boxes are made square
        cond2 = crop_h0 < crop_w0 # crop width > height

        # Crop Width > Crop Height
        elif cond2:
            lg_sq = make_large_square(crop_w0)
            lg_padded_sq = add_padding(lg_sq)
            sm_sq = make_small_square(crop_h0)
            sm_padded_sq = add_padding(sm_sq)

            # Where padded crop width is within image dimensions
            if are_dims_oob(lg_padded_sq) is False:
                # Make new crop dims equal to large padded square dims
                df.crop_width[i] = df.crop_height[i] = crop_w1 = lg_padded_sq  
                # Center position of new crop dims (adjust xmin, ymin)
                df.ymin[i], df.xmin[i] = center_coords(ymin0, xmin0, crop_w1, crop_h0, im_w, im_h, pad)

            # Where unpadded crop width is within image dimensions
            elif (are_dims_oob(lg_padded_sq) is False) and (are_dims_oob(lg_sq) is True):
                # Make new crop dims equal to large padded square dims
                df.crop_width[i] = df.crop_height[i] = crop_w1 = lg_sq  
                # Center position of new crop dims (adjust xmin, ymin)
                df.ymin[i] = ymin0 - 0.5*(min(im_h, im_w) - crop_h0)
                df.xmin[i] = 0

            # Where padded crop height is within image dimensions
            elif (are_dims_oob(lg_sq) is False) and (are_dims_oob(sm_padded_sq) is True):
                # Make new crop dimensions equal to small padded square dims
                df.crop_width[i] = df.crop_height[i] = crop_h1 = sm_padded_sq
                # Center position of new crop dims (adjust xmin, ymin)
                df.ymin[i] = ymin0 - pad
                df.xmin[i] = xmin0 + 0.5*(crop_w0 - crop_h0) - pad   

            # Where unpadded crop height is within image dimensions
            elif (are_dims_oob(sm_padded_sq) is False) and (are_dims_oob(sm_sq) is True):
                # Make new crop dimensions equal to small padded square dims
                df.crop_width[i] = df.crop_height[i] = crop_h1 = sm_sq

            # Where crop width and height are both OOB
            elif are_dims_oob(sm_sq) is False:
                # Do not crop, set values equal to image dimensions
                df.crop_width[i] = crop_w1 = im_w
                df.crop_height[i] = crop_h1 = im_h 
                df.ymin[i] = 0
                df.xmin[i] = 0 
```

## Scenario 3: crop height == crop width
<p align="center">
<a href="url"><img src="https://github.com/aubricot/computer_vision_with_eol_images/blob/master/object_detection_for_image_cropping/images/convert_bboxdims_sketch3.jpg" align="middle" width="700" ></a></p>   


```
        # Conditions determine how rectangle bounding boxes are made square
        cond3 = crop_h0 == crop_w0 # crop height = width (already square)

        # Crop Width == Crop Height
        elif cond3: 
            lg_sq = make_large_square(crop_w0)
            lg_padded_sq = add_padding(lg_sq)
            sm_sq = make_small_square(crop_h0)
            sm_padded_sq = add_padding(sm_sq)
        
            # Where padded crop width/height is within image dimensions
            if are_dims_oob(lg_padded_sq) is False:            
                # Make new crop dims equal to large padded square dims
                df.crop_width[i] = df.crop_height[i] = crop_w1 = crop_h1 = lg_padded_sq
                # Center position of new crop dims (adjust xmin, ymin)
                df.xmin[i], df.ymin[i] = center_coords(xmin0, ymin0, crop_w0, crop_w1, im_w, im_h, pad)
                
            # Where unpadded crop width/height is within image dimensions
            elif (are_dims_oob(lg_padded_sq) is True) and (are_dims_oob(lg_sq) is False):
                # Both coords not OOB, no changes needed
                if (ymax0 <= im_h) and (xmax0 <= im_w):
                    pass
                
                # Topright X coord OOB (+), shift cropping box left
                elif (ymax0 <= im_h) and (xmax0 > im_w):  
                    df.xmin[i] = xmin0 - (xmax0 - im_w)
                # Topright Y coord OOB (+), shift cropping box down
                elif (ymax0 > im_h) and (xmax0 <= im_w):
                    df.ymin[i] = ymin0 - (ymax0 - im_h)
                # X and Y coords OOB (+), shift cropping box down and left   
                elif (ymax0 > im_h) and (xmax0 > im_w):
                    df.ymin[i] = ymin0 - (ymax0 - im_h)
                    df.xmin[i] = xmin0 - (xmax0 - im_w)
```

```
    # Image coordinates should be positive, set negative xmin and ymin values to 0
    df.xmin[df.xmin < 0] = 0
    df.ymin[df.ymin < 0] = 0
    print("Cropping coordinates, made square and with {}% padding: \n{}".format(percent_pad, df.head()))

    # Print time to run script
    print ('Run time: {} seconds'.format(format(time.time()- start_time, '.2f')))

    return df
```