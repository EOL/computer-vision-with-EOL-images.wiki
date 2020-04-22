### Object detection for image cropping: Detailed documentation for Eli 
**Multitaxa**   
For additional information, see [github.com/aubricot/computer_vision_with_eol_images/tree/master/object_detection_for_image_cropping](https://github.com/aubricot/computer_vision_with_eol_images/tree/master/object_detection_for_image_cropping).   
22 April 2020

**Model used for final crops**   
Faster-RCNN Inception v2

[Steps 1-4b already done by Katie, to run additional images through object detector, Eli only needs to do steps 4c-6]

**Step 1) Get all EOL user cropping data available for Squamata, Coleoptera, Anura, Carnivora**   
#### Script(s)
split_eolusercrops.py
#### Input file(s)
image_crops_withEOL_pk.txt
#### Output file(s)
squamata_crops.tsv
coleoptera_crops.tsv
anura_crops.tsv
carnivora_crops.tsv
#### Detailed steps
Get all cropping data available for Squamata, Coleoptera, Anura and Carnivora from EOL user crops file (image_crops_withEOL_pk.txt). Split crop dimensions into multiple columns (height, width, ymin, ymax, xmin, xmax). Export subset of crops for each taxon in multitaxa model (squamata_crops.tsv, coleoptera_crops.tsv, anura_crops.tsv, carnivora_crops.tsv).

**Step 2) Split EOL user crops into train and test datasets**
#### Script(s)
multitaxa_split_train_test.ipynb
#### Input file(s)
squamata_crops.tsv
coleoptera_crops.tsv
anura_crops.tsv
carnivora_crops.tsv
#### Output file(s)
squamata_crops_train.tsv
squamata_crops_test.tsv
coleoptera_crops_train.tsv
coleoptera_crops_test.tsv
anura_crops_train.tsv
anura_crops_test.tsv
carnivora_crops_train.tsv
carnivora_crops_test.tsv
#### Detailed steps
Following the Pareto principle, split 80% of the original EOL crops dataset for each taxon (consisting of images and cropping dimensions; ex: squamata_crops.tsv) to create a train dataset (ex: squamata_crops_train.tsv) and use the remaining 20% to create a test dataset (ex: squamata_crops_test.tsv). 

**Step 3) Pre-process train and test datasets**
#### Script(s)
multitaxa_preprocessing.ipynb
#### Input file(s)
squamata_crops_train.tsv
squamata_crops_test.tsv
coleoptera_crops_train.tsv
coleoptera_crops_test.tsv
anura_crops_train.tsv
anura_crops_test.tsv
carnivora_crops_train.tsv
carnivora_crops_test.tsv
#### Output file(s)
[files generated for each taxon in case want to test/train models with only 1 taxon at a time, example for squamata shown]
squamata_crops_train_aug.tsv
squamata_crops_train_notaug.tsv
squamata_crops_train_aug_all.tsv
squamata_crops_train_aug_all_transf.tsv
squamata_crops_train_aug_fin.csv
squamata_crops_test_notaug.tsv
squamata_crops_test_notaug_transf.tsv
squamata_crops_test_notaug_fin.csv
[files generated for all taxa pooled, to train/test models with all taxa simultaneously]
multitaxa_crops_train.tsv
multitaxa_crops_train_aug_all_fin.csv
multitaxa_crops_train_aug_all_fin_foreli.sv
multitaxa_crops_test.tsv
multitaxa_crops_test_notaug.tsv
multitaxa_crops_test_notaug_fin.csv
multitaxa_crops_test_notaug_fin_foreli.tsv
#### Detailed steps
Test and train datasets for each taxon (consisting of images and cropping dimensions) exported from multitaxa_split_train_test.ipynb are pre-processed and transformed to formatting standards for use with YOLO via Darkflow and SSD and Faster-RCNN object detection models implemented in Tensorflow. All train and test images are also downloaded to Google Drive for future use training and testing. Train images are pooled for all taxon and saved in one folder (‘train/images/’). Test images are saved in folders for each taxon (ex: ‘train/test_images_squamata/’) and in a pooled folder (‘train/test_images/’) for testing model performance on all taxa simultaneously. Before reformatting to object detection model standards, training data is augmented using the imgaug library. Image augmentation is used to increase training data sample size and diversity to reduce overfitting when training object detection models. Both images and cropping coordinates are augmented.   

**Note: Train Image sections need to be run once for each taxon. Change taxon names where you see 'TO DO' (ie. find -> "squamata" and replace it with "coleoptera").**    

The Test Images section has individual blocks for each taxon and you do not need to change names. The final train dataset ( is pooled for all taxa after augmenting and consists of augmented and unaugmented images and cropping coordinates. The final test dataset is pooled for all taxa and contains only un-augmented images and cropping coordinates.

**Step 4) Object Detection**
#### Script(s)
multitaxa_train_tf_rcnns.ipynb
#### Input file(s)
multitaxa_crops_train_aug_all_fin.csv
multitaxa_crops_notaug_fin.csv
https://editors.eol.org/other_files/bundle_images/files/images_for_Squamata_20K_breakdown_download_000001.txt
https://editors.eol.org/other_files/bundle_images/files/images_for_Coleoptera_20K_breakdown_download_000001.txt
https://editors.eol.org/other_files/bundle_images/files/images_for_Anura_20K_breakdown_download_000001.txt
https://editors.eol.org/other_files/bundle_images/files/images_for_Carnivora_20K_breakdown_download_000001.txt
#### Output file(s)
squamata_det_crops_20000.tsv
coleoptera_det_crops_20000.tsv
anura_det_crops_20000.tsv
carnivora_det_crops_20000.tsv
#### Detailed steps
Open multitaxa_train_tf_rcnns.ipynb.   
**Step 4a)** Train object detection model: In "Convert training data to tf.record format," multitaxa crop data (multitaxa_crops_train_aug_all_fin.csv, multitaxa_crops_notaug_fin.csv) is used to create tf.record annotation files that are used for training and testing Tensorflow models. In “Train the model,” Faster-RCNN models are trained until loss<1, for up to 30 hours (Faster-RCNN Inception v2 was trained for 200,000 steps).  
 
**Step 4b)** Test object detection model: Faster-RCNN Inception v2 is tested on test images. In “When finished training,” model performance is measured using mAP (mean average precision) and AR (average recall).   

**[Eli to-do: to run additional images through object detector, follow steps 4c-6 below]**   
**Step 4c)** Use chosen object detection model (Faster-RCNN Inception v2) to generate bounding boxes around Squamata, Coleoptera, Anura and Carnivora in EOL images: Under “Run test images through the trained object detector,” test the object detector with a few images to see that everything is built and running properly. In subsection, “Run test images through object detector,” there is an option to export cropping results as boxes drawn on images saved to Google Drive (lines 29-31).

Next, under “Run EOL image bundles through the trained object detector & save results for cropping,” run steps separately for each taxon image bundle. Search for ‘TO DO’ and update taxon/file names based on which taxa you are using. Load in EOL image bundle for object detection (ex: https://editors.eol.org/other_files/bundle_images/files/images_for_Squamata_20K_breakdown_download_000001.txt). Export results to tsv file (ex: squamata_det_crops_20000.tsv). Note: for large numbers of images, can run detection in batches and export results to squamata_det_crops_20000_a.tsv, squamata_det_crops_20000_b.tsv, etc.). 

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