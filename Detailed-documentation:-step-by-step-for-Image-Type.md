### Classification for image tagging: step-by-step documentation with input and output files
**Flowers/Fruits**   
For additional information, see [github.com/aubricot/computer_vision_with_eol_images](https://github.com/aubricot/computer_vision_with_eol_images). Eli To Do starts at Step 5.  
2 Nov 2020

**Model used for final tags**   
MobileNet SSD v2 attempt 13
 
**Step 1) Pre-process training data in Google Drive** 
 
#### Script(s)
image_type_preprocessing.ipynb

#### Input file(s)
https://editors.eol.org/other_files/bundle_images/classifier/maps.txt   
https://editors.eol.org/other_files/bundle_images/classifier/Phylogeny_images.txt
https://editors.eol.org/other_files/bundle_images/classifier/herbarium_sheets_download.txt   
https://editors.eol.org/other_files/bundle_images/classifier/herbarium_sheets_download.txt   
https://editors.eol.org/other_files/bundle_images/classifier/Zoological_illustrations_download.txt   
/content/drive/'My Drive'/summer20/classification/flower_fruit/backup_img_befevenclassnum/null.zip   
https://editors.eol.org/other_files/bundle_images/files/images_for_Aves_20K_breakdown_download_000001.txt   
https://editors.eol.org/other_files/bundle_images/files/images_for_Chiroptera_20K_breakdown_download_000001.txt   
https://editors.eol.org/other_files/bundle_images/files/images_for_Lepidoptera_20K_breakdown_download_000001.txt   
https://editors.eol.org/other_files/bundle_images/files/images_for_Squamata_20K_breakdown_download_000001.txt   
https://editors.eol.org/other_files/bundle_images/files/images_for_Coleoptera_20K_breakdown_download_000001.txt   
https://editors.eol.org/other_files/bundle_images/files/images_for_Anura_20K_breakdown_download_000001.txt   
https://editors.eol.org/other_files/bundle_images/files/images_for_Carnivora_20K_breakdown_download_000001.txt   

#### Output file(s)
Training data   
&nbsp;|-image_type     
&nbsp;&nbsp;&nbsp;|-images   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-maps  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-phylo   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-herb   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-illus   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-null   

#### Detailed steps
Download images from EOL, Wikimedia Commons, and Flickr BHL image bundles to Google Drive to respected image folders for image type classes. Then, go to Google Drive and visually inspect images in each folder to determine and apply exclusion criteria for consistent classes with representative images. Next, build a null image class from previously generated EOL botanical and zoological image bundles. The number of training images per class should be even. Only 600 images of phylogenies were found, so the folder is expanded using image augmentation, because all other classes had >2,000 images. This increases training dataset size. After expanding phylogeny images, excess images from training class folders with >3,000 images are deleted so that training dataset sizes are relatively even per class.

**Step 2) Build & train classification models** 

#### Script(s)
image_type_train.ipynb   

#### Input file(s)
Training data   
&nbsp;|-image_type     
&nbsp;&nbsp;&nbsp;|-images   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-maps  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-phylo   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-herb   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-illus   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-null   

#### Output file(s)   
&nbsp;|-image_type     
&nbsp;&nbsp;&nbsp;|-saved_models   
&nbsp;&nbsp;&nbsp;|-train_graphs   

#### Detailed steps
After preparing the training dataset in Google Drive in Step 1, build and train classification models using [image_type_train.ipynb](https://github.com/aubricot/computer_vision_with_eol_images/blob/master/classification_for_image_tagging/image_type/image_type_train.ipynb). Form fields and dropdown menus within the notebook walk you through model selection, adjusting hyperparameters, training, and the display of trained models. After training is finished, choose the N-best models (MobileNet attempts 13 and 14; Inception attemps 11 and 15) based on accuracy values and optimal learning (minimizing over/underfit) by inspecting train_graphs for each training session. Keep trying new training attempts with adjusted hyperparameters until desired results are achieved.

**Step 3) Determine model prediction confidence thresholds to use for classification** 

#### Script(s)
inspect_train_results.ipynb   

#### Input file(s)
&nbsp;|-image_type     
Saved models   
&nbsp;&nbsp;&nbsp;|-saved_models    
Test images   
&nbsp;&nbsp;&nbsp;|-images   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-maps  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-phylo   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-herb   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-illus   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-null   

#### Output file(s)
&nbsp;|-image_type     
&nbsp;&nbsp;&nbsp;|-det_conf_threshold   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-figs   

#### Detailed steps
Review false and positive detections by class for all N-best attempts/models chosen in Step 2. Select trained model and prediction confidence threshold values to use for classifying image type for EOL images. Threshold values should be chosen that maximize coverage and minimize error. All models performed well for maps, phylogenies, herbarium sheets, and null images. All models performed poorly for illustrations. MobileNet SSDv2 training attempt 13 (confidence>1.6) was selected to generate image type tags. To maximize coverage of illustrated images, an additional step was added to classify images as photographic or non-photographic. Both sets of tags will be added to images to improve user image searching abilities.

**Step 4) Cartoonize images to classify as photographic or not**   

#### Script(s)   
cartoonize_images.ipynb   

#### Input file(s)   
Test images   
&nbsp;&nbsp;&nbsp;|-images   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-maps  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-phylo   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-herb   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-illus   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-null   

#### Output file(s)   
&nbsp;|-image_type      
&nbsp;&nbsp;&nbsp;|-image_data   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-herbcartoonifcation_values.csv   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-mapscartoonifcation_values.csv   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-illuscartoonifcation_values.csv   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-nullcartoonifcation_values.csv   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-herb_cartoonization_hists.png   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-maps_cartoonization_hists.png   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-illus_cartoonization_hists.png   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-null_cartoonization_hists.png   

#### Detailed steps
Cartoonify 500 images from each class, then compare change in color values. If change is above a certain threshold, then image is likely a photograph. If change below a certain threshold, image is likely a cartoon/non-photograph. Manhattan norm per pixel was determined to be the best indicator of photograph (>2) or not (<2).

--- **START HERE: ELI TO DO** ---

**Step 5) Classify images as photographic or not, then classify into image types, post-process results, and display outcomes** 

#### Script(s)   
classify_images.ipynb   

#### Input file(s)   
Saved Models    
&nbsp;|-image_type      
&nbsp;&nbsp;&nbsp;|-saved_models   
https://editors.eol.org/other_files/bundle_images/files/images_for_Anura_20K_breakdown_000001.txt

#### Output file(s)   
&nbsp;|-image_type      
&nbsp;&nbsp;&nbsp;|-results   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-tags_imtype_20k_a.tsv   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-tags_imtype_20k_b.tsv   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-tags_imtype_20k_c.tsv   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-tags_imtype_20k_d.tsv   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-tags_imtype_20k_finaltags.tsv   

#### Detailed steps
Run images through classification models selected in Step 2. Then post-process results using confidence values chosen in Step 3 and cartoonization values chosen in Step 4. Display final classification tags on images and verify that they are as expected (or further fine-tune confidence thresholds).