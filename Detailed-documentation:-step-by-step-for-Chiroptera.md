### Object detection for image cropping: step-by-step documentation with input and output files   
**Chiroptera**    
For additional information, see [github.com/aubricot/computer_vision_with_eol_images](https://github.com/aubricot/computer_vision_with_eol_images).
18 Mar 2020

**Model used for final crops**   
Faster-RCNN

[Steps 1-4b already done by Katie, to run additional images through object detector, Eli only needs to do steps 4c-6]   

**Step 1) Get all EOL user cropping data available for Chiroptera**   
#### Script(s)
split_eolusercrops.py
#### Input file(s)
image_crops_withEOL_pk.txt
#### Output file(s)
chiroptera_crops.tsv
#### Detailed steps
Get all cropping data available for Chiroptera from EOL user crops file (image_crops_withEOL_pk.txt). Split crop dimensions into multiple columns (height, width, ymin, ymax, xmin, xmax). Export Chiroptera crops subset (chiroptera_crops.tsv).

**Step 2) Split EOL user crops into train and test datasets**   
#### Script(s)
chiroptera_split_train_test.ipynb
#### Input file(s)
chiroptera_crops.tsv
#### Output file(s)
chiroptera_crops_train.tsv
chiroptera_crops_test.tsv
#### Detailed steps
Following the Pareto principle, split 80% of the original EOL crops dataset (consisting of images and cropping dimensions) to create the train dataset (chiroptera_crops_train.tsv) and use the remaining 20% for the test dataset (chiroptera_crops_test.tsv). 

**Step 3) Pre-process train and test datasets**   
#### Script(s)
chiroptera_preprocessing.ipynb
#### Input file(s)
chiroptera_crops_train.tsv
chiroptera_crops_test.tsv
#### Output file(s)
chiroptera_crops_train_aug.tsv
chiroptera_crops_train_notaug.tsv
chiroptera_crops_train_aug_all.tsv
chiroptera_crops_train_aug_all_transf.tsv
chiroptera_crops_train_aug_fin.csv
chiroptera_crops_test_notaug.tsv
chiroptera_crops_test_notaug_transf.tsv
chiroptera_crops_test_notaug_fin.csv
#### Detailed steps
Test and train datasets (consisting of images and cropping dimensions) exported from chiroptera_split_train_test.ipynb are pre-processed and transformed to formatting standards for use with YOLO via Darkflow and SSD and Faster-RCNN object detection models implemented in Tensorflow. All train and test images are also downloaded to Google Drive for future use training and testing. Before reformatting to object detection model standards, training data is augmented using the imgaug library. Image augmentation is used to increase training data sample size and diversity to reduce overfitting when training object detection models. Both images and cropping coordinates are augmented. The final train dataset consists of augmented and unaugmented images and cropping coordinates. The final test dataset contains only un-augmented images and cropping coordinates.

**Step 4) Object Detection**   
#### Script(s)
chiroptera_train_tf_ssd_rcnn.ipynb
#### Input file(s)
chiroptera_crops_train.csv
chiroptera_crops_test.csv
https://editors.eol.org/other_files/bundle_images/files/images_for_Chiroptera_breakdown_download_000001.txt
https://editors.eol.org/other_files/bundle_images/files/images_for_Chiroptera_20K_breakdown_download_000001.txt
#### Output file(s)
chiroptera_det_crops_1000.tsv
chiroptera_det_crops_20000.tsv
#### Detailed steps
Open chiroptera_train_tf_ssd_rcnn.ipynb. 
Step 4a) Train object detection model: In "Convert training data to tf.record format," chiroptera crop data (chiroptera_crops_train.csv, chiroptera_crops_test.csv) is used to create tf.record annotation files. In “Train the model,” Faster-RCNN model is trained until loss<1, for up to 30 hours (Faster-RCNN was trained for 200,000 steps).
Step 4b) Test object detection model: Faster-RCNN is tested on test image. In “When finished training,” model performance is measured using mAP (mean average precision) and AR (average recall). 

[Eli to-do: to run additional images through object detector, follow steps 4c-6 below]
Step 4c) Use chosen object detection model to generate bounding boxes around bats in EOL images: Under “Run test images through object detector,” test the object detector with a few images to see that everything is built and running properly. Next, under “Run EOL image bundles through the trained object detector & save results for cropping,”
load in EOL image bundle for object detection (ex: https://editors.eol.org/other_files/bundle_images/files/images_for_Chiroptera_breakdown_download_000001.txt). Export results to tsv file (ex: chiroptera_det_crops_1000.tsv). Note: for large numbers of images, can run detection in batches and export results to chiroptera_det_crops_20000_a.tsv, chiroptera_det_crops_20000_b.tsv, etc.). 

**Step 5) Convert bounding boxes to square, centered image cropping coordinates**       
#### Script(s)
chiroptera_convert_bboxdims.py
#### Input file(s)
chiroptera_det_crops_1000.tsv
chiroptera_det_crops_20000.tsv
images_for_Chiroptera_breakdown_000001.txt
images_for_Chiroptera_20K_breakdown_000001.txt
#### Output file(s)
chiroptera_crops_rcnn_1000img.tsv
chiroptera_crops_rcnn_20000img.tsv
chiroptera_crops_rcnn_1000img_display_test.tsv
chiroptera_crops_rcnn_20000img_display_test.tsv
#### Detailed steps
For bounding box coordinates exported from Step 4c (ex: chiroptera_det_crops_1000.tsv), use chiroptera_convert_bboxdims.py to remove out of bounds values, convert dimensions to square, and re-format results to EOL crop coordinate formatting standards. Line 44 matches image_url to other EOL image identifiers (dataObjectVersionIDs and identifier) using EOL breakdown file (ex: images_for_Chiroptera_breakdown_000001.txt). Export square, padded cropping dimensions to display test file (ex: chiroptera_crops_rcnn_1000img_display_test.tsv) for use in Step 6 below. Final crop dimensions are formatted to EOL cropping standards and exported (ex: chiroptera_crops_rcnn_1000img.tsv).

Note: If you exported a large image dataset in batches (ex: chiroptera_det_crops_20000_a.tsv, chiroptera_det_crops_20000_b.tsv, etc.), you must first combine them using merge_tsvs.py, then proceed with “Detailed steps” above.

**Step 6) Display converted cropping coordinates on images**    
#### Script(s)
coordinates_display_test.ipynb
#### Input file(s)
chiroptera_crops_rcnn_1000img_display_test.tsv
chiroptera_crops_rcnn_20000img_display_test.tsv
#### Output file(s)
none
#### Detailed steps
Upload display test file to Google Drive (ex: chiroptera_crops_rcnn_1000img_display_test.tsv). Open coordinates_display_test.ipynb and include the path to display test file. Then, display square, padded crop coordinates from Step 5 on images in Google Colab and verify that the transformations in chiroptera_convert_bboxdims.py are appropriate (or to fine tune accordingly and return to Step 5, ex: adjust padding amount). 
