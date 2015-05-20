# Introduction

**Find-Object 0.4 required**

This tutorial will show how to compute the likelihood of a scene with all objects (e.g. where objects are places). In some way, it is the same step used in [RTAB-Map](http://introlab.github.io/rtabmap/) to know how likely the current place looks like an old one (or pre-trained one).

In contrast to classic Find-Object usage (where we match descriptors from the objects to those in a vocabulary created with descriptors extracted from the scene), we create a vocabulary from all the objects' descriptors and we match scene's descriptors to this vocabulary. It is the **inverted search mode**.

**EDIT**: With version 0.4.4, you can activate `General/IncrementalVocabulary` parameter to have better results.

Video: 

[![Inverted search example](http://img.youtube.com/vi/fMCf44sECoQ/0.jpg)](http://www.youtube.com/watch?v=fMCf44sECoQ)

# Details 
  1. Download the [training dataset](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/tutorial_training_dataset.zip) and the [evaluation dataset](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/tutorial_evaluation_dataset.zip) (there are 100 images in each zip file corresponding to 2 traversals of the same area with a hand-held camera; the full dataset can be found [here](https://introlab.3it.usherbrooke.ca/mediawiki-introlab/index.php/RTAB-Map#Data_sets)).
  2. Start Find-Object and reset all settings to default (menu "Edit->Restore all default settings").
  3. Open Parameters panel (menu "View->Parameters") and go to "Detector_Descriptor" section. From there scroll down to SURF parameters. Uncheck "SURF_extended" parameter and set "SURF_hessianThreshold" to 150. 
    
   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/1.png)
 
  4. In the `General` section of the parameters, check `controlsShown` and `invertedSearch`. Uncheck `mirrorView`.
   * **Version 0.4.4**, activate `incrementalVocabulary`, this will give better results.

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/2.png)
 
  5. Open the likelihood panel (menu "View->Likelihood"). When detecting, this will show the likelihood score of the scene with all the objects.

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/3.png)
 
  6. Load objects from the training dataset previously downloaded by using the menu "Edit->Add objects from files...". Select all the files in the directory of the training dataset. This may take a while until all images are processed (extracting features and creating the vocabulary).

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/4.png)
 

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/5.png)
 
  7. You can resize the objects size by moving the scroll bar next to "Update objects".

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/6.png)
 

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/7.png)
 
  8. Setup the camera to use a directory of images by using menu "Edit->Camera from directory of images...", then select the evaluation dataset.

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/8.png)
 

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/9.png)
 
  9. Press "Space" or action "Play" and observe what is going on. This would look like the demo video above. Note that the "Objects" panel scrolls automatically to object with the highest likelihood score. A rectangle is shown if the homography can be computed.

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/10.png)
 

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/11.png)
 
  10. On the likelihood plot, you can mouse over the dots to show the related image.

   ![](https://raw.githubusercontent.com/wiki/introlab/find-object/doc/tutorial3/12.png)
 


  