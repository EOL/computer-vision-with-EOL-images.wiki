### Object detection for image tagging: step-by-step documentation with input and output files   
# All tags use the same pipeline with modified filenames, bundles, and post-processing steps. See example below for flower and fruit tagging   
For additional information, see [github.com/aubricot/computer_vision_with_eol_images/object_detection_for_image_tagging](https://github.com/aubricot/computer_vision_with_eol_images/object_detection_for_image_tagging)   
6 January 2025

**Model used for final crops**   
YOLO v3 (pre-trained on Google Open Images)

---
**To run images through pre-trained EOL object detector, follow steps below**   
--<>--<>--<>--<>--<>--<>--<>--<>--<>--<>--<>--<>--<>---   
#### Step 1) Generate tags for EOL images  
#### Script(s)
flower_fruit_generate_tags_yolov3.ipynb
#### Input file(s)
https://editors.eol.org/other_files/bundle_images/files/images_for_Angiosperms_20K_breakdown_download_000030.txt
sample EOL image for inference automatically loaded into notebook (ex: 542.8209936861.jpg) with option to use your own image instead
#### Output file(s)
all_predictions.txt
flower_fruit_tags_a.tsv  
flower_fruit_tags_b.tsv  
flower_fruit_tags_c.tsv  
flower_fruit_tags_d.tsv  
flower_fruit_tags_final.tsv  
#### Detailed steps
Run EOL 20k bundle images through trained object detector in 4 batches to generate detection boxes for each image saved as individual files (ex: For butterflybush.jpeg, detection files would be named butterflybush.txt). Next, concatenate detections for batch to one file (ex: all_predictions.txt) and convert numeric class names to their corresponding labels before saving to batch tagging file (ex: flower_fruit_tags_a.tsv). Run all Generate Tags for Images steps 4 times (once for each batch). After batch tagging files A-D are created, post-process detection results to combine batches to one file (ex: flower_fruit_tags_final.tsv) and post-process to convert detection tags to desired image tags (ex for flower/fruit: Keep all detected "Flower" and "Fruit" tags. Also keep tags for "Food" because upon manual inspection, sometimes fruits were tagged as food and this helps maximize coverage. Then, remove all not desired tags). Finally, display tags on images and verify that the post-processing steps are appropriate (or to fine tune accordingly, ex: modify groups to keep or convert to different values). 