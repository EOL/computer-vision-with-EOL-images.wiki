### Object detection for image cropping: step-by-step documentation with input and output files   
**Multitaxa**   
For additional information, see [github.com/aubricot/computer_vision_with_eol_images/tree/master/object_detection_for_image_cropping](https://github.com/aubricot/computer_vision_with_eol_images/tree/master/object_detection_for_image_cropping).   
14 October 2021

**Model used for final crops**   
Faster-RCNN Inception v2

[Only do Steps 1-2 if training new object detector. To run images through pre-trained EOL object detector, proceed to step 3.]   

**Step 1) Pre-process train and test datasets**   
#### Script(s)
multitaxa_preprocessing.ipynb
#### Input file(s)
image_crops_withEOL_pk.txt
#### Output file(s)
squamata_crops.tsv
squamata_crops_train.tsv  
squamata_crops_train_aug.tsv  
coleoptera_crops.tsv
coleoptera_crops_train.tsv  
coleoptera_crops_train_aug.tsv 
anura_crops.tsv
anura_crops_train.tsv  
anura_crops_train_aug.tsv 
carnivora_crops.tsv
carnivora_crops_train.tsv  
carnivora_crops_train_aug.tsv 
Multitaxa_crops_train_aug.csv
Multitaxa_crops_train_aug_oob_rem_fin.csv
squamata_crops_test_notaug.tsv  
squamata_crops_test.tsv  
coleoptera_crops_test_notaug.tsv  
coleoptera_crops_test.tsv  
anura_crops_test_notaug.tsv  
anura_crops_test.tsv  
carnivora_crops_test_notaug.tsv  
carnivora_crops_test.tsv  
Multitaxa_crops_test_notaug_oob_rem_fin.csv
#### Detailed steps
*Set up train and test datasets*  
Get all cropping data for multitaxa classes (squamata, coleoptera, anura, carnivora) from EOL user crops file (image_crops_withEOL_pk.txt). Split crop dimensions into multiple columns (height, width, ymin, ymax, xmin, xmax). Export multitaxa crops subsets (ex: squamata_crops.tsv). Following the Pareto principle, split 80% of the original EOL crops dataset (consisting of images and cropping dimensions) to create the train dataset (ex: squamata_crops_train.tsv) and use the remaining 20% for the test dataset (ex: squamata_crops_test.tsv).

*Pre-process train images & Pre-process test images*  
Test and train datasets are pre-processed and transformed to formatting standards for use with YOLO via Darkflow and SSD and Faster-RCNN object detection models implemented in Tensorflow. All train and test images are also downloaded to Google Drive for use training and testing. Before reformatting to object detection model standards, training data is augmented using the imgaug library. Image augmentation is used to increase training data sample size and diversity to reduce overfitting when training object detection models. Both images and cropping coordinates are augmented. After augmentation, out of bounds values are removed. The final train dataset consists of augmented and unaugmented images and cropping coordinates. The final test dataset contains only un-augmented images and cropping coordinates.

*Inspect pre-processed crops on images*  
Visualize and evaluate bounding box transformations in steps 1b and 1c. If needed, adjust "iaa.Sequential" augmentation parameters and/or "remove_oob" transformations above and re-visualize until desired results are achieved. 
  
**Step 2) Train object detectors**
#### Script(s)
multitaxa_train_tf2_rcnns.ipynb
#### Input file(s)
Multitaxa_crops_train_aug_oob_rem_fin.csv
Multitaxa_crops_test_notaug_oob_rem_fin.csv
#### Output file(s)
tf.record (in images/ and test_images/)
pipeline.config
labelmap.pbtxt
frozen_inference_graph.pb
#### Detailed steps
In "Model preparation (only run once)," pre-trained models are downloaded and files needed for training the model are made (Multitaxa crop data input files are converted to tf.record annotation files; a label map for Multitaxa classes and model config files are modified). In “Train the model,” Faster-RCNN models are trained until loss<1, for up to 30 hours (Faster-RCNN Inception v2 was trained for 200,000 steps). 

[To-do: to run images through pre-trained EOL object detector, follow steps below] 
***Step 3) Generate square cropping coordinates around bats in EOL images**.  
#### Script(s)
chiroptera_generate_crops_tf2.ipynb  
#### Input file(s)
frozen_inference_graph.pb  
labelmap.pbtxt
hhttps://editors.eol.org/other_files/bundle_images/files/images_for_Squamata_20K_breakdown_download_000001.txt
https://editors.eol.org/other_files/bundle_images/files/images_for_Coleoptera_20K_breakdown_download_000001.txt
https://editors.eol.org/other_files/bundle_images/files/images_for_Anura_20K_breakdown_download_000001.txt
https://editors.eol.org/other_files/bundle_images/files/images_for_Carnivora_20K_breakdown_download_000001.txt

#### Output file(s)
N
**Step 5) Convert bounding boxes to square, centered image cropping coordinates** 
#### Script(s)
multitaxa_convert_bboxdims.py
#### Input file(s)
squamata_det_crops_20000.tsv
images_for_Squamata_20K_breakdown_000001.txt
coleoptera_det_crops_20000.tsv
images_for_Coleoptera_20K_breakdown_000001.txt
anura_det_crops_20000.tsv
images_for_Anura_20K_breakdown_000001.txt
carnivora_det_crops_20000.tsv
images_for_Carnivora_20K_breakdown_000001.txt
#### Output file(s)
squamata_crops_rcnn_i_20000img.tsv
squamata_crops_rcnn_i_20000img_display_test.tsv
coleoptera_crops_rcnn_i_20000img.tsv
coleoptera_crops_rcnn_i_20000img_display_test.tsv
anura_crops_rcnn_i_20000img.tsv
anura_crops_rcnn_i_20000img_display_test.tsv
carnivora_crops_rcnn_i_20000img.tsv
carnivora_crops_rcnn_i_20000img_display_test.tsv
#### Detailed steps
For bounding box coordinates exported from Step 4c (ex: squamata_det_crops_20000.tsv), use multitaxa_convert_bboxdims.py to remove out of bounds values, convert dimensions to square, and re-format results to EOL crop coordinate formatting standards separately for each taxon. Search for ‘TO DO’ and update taxon/file names based on which taxa you are using. Lines 54-65 match image_urls to other EOL image identifiers (dataObjectVersionIDs and identifier) using EOL breakdown files (ex: images_for_Squamata_20K_breakdown_000001.txt). Export square, padded cropping dimensions to display test file (ex: squamata_crops_rcnn_i_20000img_display_test.tsv) for use in Step 6 below.   
Final crop dimensions are formatted to EOL cropping standards. In lines 299-308, only true detection values are filtered for export (for example: If running on Squamata batch images, only detections for the taxon "Squamata" are included). Square, padded cropping dimensions are exported (ex: squamata_crops_rcnn_i_20000img.tsv).

Note: If you exported a large image dataset in batches (ex: squamata_det_crops_20000_a.tsv, squamata_det_crops_20000_b.tsv, etc.), you must first combine them using merge_tsvs.py, then proceed with “Detailed steps” above.

**Step 6) Display converted cropping coordinates on images**
#### Script(s)
coordinates_display_test.ipynb
#### Input file(s)
squamata_crops_rcnn_i_20000img_display_test.tsv
coleoptera_crops_rcnn_i_20000img_display_test.tsv
anura_crops_rcnn_i_20000img_display_test.tsv
carnivora_crops_rcnn_i_20000img_display_test.tsv
#### Output file(s)
none
#### Detailed steps
Upload display test file to Google Drive (ex: squamata_crops_rcnn_i_20000img_display_test.tsv). Open coordinates_display_test.ipynb and include the path to the display test file. Then display square, padded crop coordinates from Step 5 on images in Google Colab and verify that the transformations in multitaxa_convert_bboxdims.py are appropriate (or to fine tune accordingly and return to Step 5, ex: adjust padding amount). 