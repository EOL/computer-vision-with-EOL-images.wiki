### Classification for image tagging: step-by-step documentation with input and output files
**Flowers/Fruits**   
For additional information, see [github.com/aubricot/computer_vision_with_eol_images](https://github.com/aubricot/computer_vision_with_eol_images). Eli To Do starts at Step 4.  
29 Sep 2020   
-Update as of 31 Oct 2021--Flower classification pipelines are no longer being updated. As a result, this script is left in its state from 20 Sep 2020. Functions may become deprecated or lose functionality.--

**Model used for final tags**   
MobileNet SSD v2 attempts 7 and 11
 
**Step 1) Pre-process training data in Google Drive** 
 
#### Script(s)
flower_fruit_preprocessing.ipynb
#### Input file(s)
https://editors.eol.org/other_files/bundle_images/files/images_for_Angiosperms_max30imgPerFam_breakdown_download_000001.txt
#### Output file(s)
Training data   
&nbsp;|-flower_fruit     
&nbsp;&nbsp;&nbsp;|-images   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-01_flower   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-02_fruit   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-03_null   
&nbsp;&nbsp;&nbsp;|-other_sorted_images    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-04_other   
&nbsp;&nbsp;&nbsp;|-backup_img_befevenclassnum   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-flower.zip   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-null.zip   
&nbsp;&nbsp;&nbsp;|-sorted_train_data_counts_bef_even_classes.tsv   

#### Detailed steps
Download images from EOL Angiosperm "max 30 images per family" image bundle to Google Drive. Manually sort images into flower, fruit, null (no flowers or fruits), and other (images to be excluded that don't fit cleanly into other categories) folders. Then, return to notebook to inspect the number of images per folder and training class. The number of training images per class should be even, so the folder with the fewest images (fruit) is used as is. Other folders (flower, null) are archived and zipped before trimming the number of images contained to be even across all training folders.

**Step 2) Build & train classification models** 

#### Script(s)
flower_fruit_train.ipynb   
#### Input file(s)
Training data   
&nbsp;|-flower_fruit     
&nbsp;&nbsp;&nbsp;|-images   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-01_flower   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-02_fruit   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-03_null   
#### Output file(s)   
&nbsp;|-flower_fruit     
&nbsp;&nbsp;&nbsp;|-saved_models   
&nbsp;&nbsp;&nbsp;|-train_graphs   

#### Detailed steps
After preparing the training dataset in Google Drive in Step 1, build and train classification models using [flower_fruit_train.ipynb](https://github.com/aubricot/computer_vision_with_eol_images/blob/master/classification_for_image_tagging/flower_fruit/flower_fruit_train.ipynb). Form fields and dropdown menus within the notebook walk you through model selection, adjusting hyperparameters, training, and the display of trained models. After training is finished, choose the N-best models based on accuracy values and optimal learning (minimizing over/underfit) by inspecting train_graphs for each training session. Keep trying new training attempts with adjusted hyperparameters until desired results are acheived.

**Step 3) Determine model prediction confidence thresholds to use for classification** 

#### Script(s)
det_conf_threshold.ipynb   
#### Input file(s)
&nbsp;|-flower_fruit     
Saved models   
&nbsp;&nbsp;&nbsp;|-saved_models    
Test images   
&nbsp;&nbsp;&nbsp;|-images   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-01_flower   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-02_fruit   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-03_null   

#### Output file(s)
&nbsp;|-flower_fruit     
&nbsp;&nbsp;&nbsp;|-det_conf_threshold   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-histograms   

#### Detailed steps
Review false and positive detections by class for all N-best attempts/models chosen in Step 2. Select trained model and prediction confidence threshold values to use for classifying flowers/fruits from EOL images. Threshold values should be chosen that maximize coverage and minimize error. No single model consistently predicted flowers/fruits for test images, so two models were selected for a classification pipeline based on good performance for their respective classes. MobileNet SSDv2 training attempt 7 (output=Flower, confidence>1.6) was selected to generate tags for "reproductive structures" (flowers/fruits) and training attempt 11 (output=Null, confidence>=1.5) was selected to generate tags for "no reproductive structures." 

--- **START HERE: ELI TO DO** ---

**Step 4) Classify images, post-process results, and display outcomes** 

#### Script(s)   
classify_images.ipynb   

#### Input file(s)   
Saved Models    
&nbsp;|-flower_fruit      
&nbsp;&nbsp;&nbsp;|-saved_models   
https://editors.eol.org/other_files/bundle_images/files/images_for_Angiosperms_20K_breakdown_000031.txt

#### Output file(s)   
&nbsp;|-flower_fruit      
&nbsp;&nbsp;&nbsp;|-results   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-angiosperm_tags_flowfru_20k_a.tsv   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-angiosperm_tags_flowfru_20k_b.tsv   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-angiosperm_tags_flowfru_20k_c.tsv   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-angiosperm_tags_flowfru_20k_d.tsv   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-angiosperm_tags_flowfru_20k_finaltags.tsv   

#### Detailed steps
Run images through classification models selected in Step 2. Then post-process results using confidence values chosen in Step 3. Display final classification tags on images and verify that they are as expected (or further fine-tune confidence thresholds).