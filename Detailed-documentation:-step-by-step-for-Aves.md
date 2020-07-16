### Object detection for image cropping: step-by-step documentation with input and output files
**Aves**   
For additional information, see [github.com/aubricot/computer_vision_with_eol_images](https://github.com/aubricot/computer_vision_with_eol_images).   
18 Mar 2020

**Model used for final crops**   
Faster-RCNN

**Step 1) Object Detection**   
#### Script(s)
aves_tf_ssd_rcnn.ipynb
#### Input file(s)
https://editors.eol.org/other_files/bundle_images/files/images_for_Aves_breakdown_download_000001.txt
https://editors.eol.org/other_files/bundle_images/files/images_for_Aves_20K_breakdown_download_000001.txt
#### Output file(s)
aves_det_crops_1000.tsv
aves_det_crops_20000.tsv
### Detailed steps
Open aves_tf_ssd_rcnn.ipynb. Note, since this is using a pre-trained model no configuration files need to be modified or uploaded, so the entire notebook can be run in Colab without mounting to Google Drive. This means everything will be run and installed to the cloud new for each session. Run “Installs” and “Imports” to prepare the Tensorflow Object Detection API. Under “Model Preparation,” you can choose to use SSD or Faster-RCNN for object detection in lines 1-6. Confirm that the line for Faster RCNN Model “MODEL_NAME = 'faster_rcnn_resnet50_coco_2018_01_28'” (line 6) is used and the SSD Model (line 3) is commented out. Use all cells under “Run EOL image bundles through the trained object detector & save results for cropping” to run object detection and export cropping coordinates for EOL image bundles. Under “Prepare object detection functions and settings,” []1: adjust cropping coordinate export filename (lines 46-47). Under []2: adjust link to EOL image bundle. Under []3: adjust cropping coordinate export filename (line 6) to be the same as in []1 (lines 46-47). []4 is where the detection and actual exporting of the output file occurs. Export results to aves_det_crops_1000.tsv. Note: for large numbers of images, can run detection in batches and export results to aves_det_crops_20000_a.tsv, aves_det_crops_20000_b.tsv, etc.). 

**Step 2) Convert bounding boxes to square, centered image cropping coordinates and pad by 11%**
#### Script(s)
aves_convert_bboxdims.py
#### Input file(s)
aves_det_crops_1000.tsv
aves_det_crops_20000.tsv
images_for_Aves_breakdown_000001.txt
images_for_Aves_20K_breakdown_000001.txt
#### Output file(s)
bird_crops_rcnn_1000img.tsv
bird_crops_rcnn_20000img.tsv
bird_crops_rcnn_1000img_display_test.tsv
bird_crops_rcnn_20000img_display_test.tsv
#### Detailed steps
For bounding box coordinates exported from Step 1 (ex: aves_det_crops_1000.tsv), use aves_convert_bboxdims.py to remove out of bounds values, convert dimensions to square, pad squares by 11% image size, and re-format results to EOL crop coodinate formatting standards. Line 44 matches image_url to other EOL image identifiers (dataObjectVersionIDs and identifier) using EOL breakdown file (ex: images_for_Aves_breakdown_000001.txt). Export square, padded cropping dimensions to display test file (ex: bird_crops_rcnn_1000img_display_test.tsv) for use in Step 3 below. Final crop dimensions are formatted to EOL cropping standards and exported (ex: bird_crops_rcnn_1000img.tsv).

Note: If you exported a large image dataset in batches (ex: aves_det_crops_20000_a.tsv, aves_det_crops_20000_b.tsv, etc.), you must first combine them using merge_tsvs.py, then proceed with “Detailed steps” above.

**Step 3) Display converted cropping coordinates on images**
#### Script(s)
coordinates_display_test.ipynb
#### Input file(s)
bird_crops_yolo_1000img_display_test.tsv
bird_crops_yolo_20000img_display_test.tsv
#### Output file(s)
none
#### Detailed steps
Upload display test file to Google Drive (ex: bird_crops_rcnn_1000img_display_test.tsv). Open coordinates_display_test.ipynb and include the path to display test file. Then, display square, padded crop coordinates from Step 2 on images in Google Colab and verify that the transformations in aves_convert_bboxdims.py are appropriate (or to fine tune accordingly and return to Step 2, ex: adjust padding amount). 
