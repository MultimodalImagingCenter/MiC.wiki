<img src="https://github.com/MultimodalImagingCenter/MiC/assets/93767992/c3d815cf-9233-48f9-ae8b-9c49f1b30e6f" width="100" >

## About

MiC is an ImageJ plugin to compare segmentation masks. 
- It computes the number of **true positive (TP)**, **false positives (FP)** and **false negatives (FN)**
	+ at pixel level 
	+ at object level with an overlap (or intersection over union  - IoU) of 0.5
		+ possibility of varying IoU 
- It computes metrics
	+ **Precision** defined as $\frac{TP}{TP + FP}$
	+ **Recall** (or sensitivity) defined as $\frac{TP}{TP + FN}$
	+ **Jaccard index** (or global perecision) defined as $\frac{TP}{TP + FP + FN}$
	+ **F1-measure** (or Sorensen Dice Coefficient - DSC) defined as $\frac{2TP}{2TP + FP + FN}$
- It displays the **superposition of the two masks** with a color code 
- It displays the **plots** corresponding to metrics as function of IoU
- All computed values are stored in **result tables** that can be exported in excel or csv format
- possibility to work on **stacks**. It works only in **2D** for now, each slice will be compared to corresponding slice. If varying IoU, an additional plot is displayed with metrics corresponding to the sum of TPs, FNs and FPs on all images.
- the plugin is **macro recordable**

## Usage

run >Plugin>MiC>Mask instant Comparator 3D

![MiC3D_dialog](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/94a42c4a-7165-4644-863d-8b39954f79b4)

### Parameters

Selection of images to work with 
+ Truth mask image
+ Test mask image

Selection of level for metrics computations
+ Pixel
+ Object (IoU=0.5)
+ Object (Varying IoU)

Selection of parameter for varying threshold for the object level with varying IoU
+ Minimum IoU threshold (0-1)
+ Maximum IoU threshold (0-1)
+ Increment of IoU threshold (0-1)

Selection of outputs
+ Show composite images
+ Show graphs 
+ Show summary graph (Stacks)
+ Show GT objects correspondence table

Selection of filters on objects to remove objects touching border of image or small objects that might be due to noise

+ Minimum size for objects (pixels)
+ Minimum distance to border (pixels)
	* -1 to remove nothing
	* 0 to remove object touching borders
	* higher values to define a minimal distance of object's center to border


### Outputs description

Once the program ends the computation, several outputs are displayed.

![MiC3D_output](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/853a859d-ea96-4bbc-ab16-11d3c6132d3d)

Depending on the choice of parameters, the outputs consist of 
+ one superimposed masks (if "show composite images" is checked)
+ one image showing correspondence table with IoU scores.
+ one plot if the varying IoU is selected and "show graphs" is checked. It displays the 4 metrics score on ordinate and IoU on abscissa 	
+ several result tables
	- one containing counts of TP, FP, FN, metrics at pixel / object level
	- one containing counts with varying IoU

#### image: IoU0 5_composite_Truth_GT_VS_mask

![composite explanation](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/1c1c6d65-fe22-4958-baf6-808373f96635)

This stack of images is displayed when the option "Show composite images" is selected. The IoU threshold used is 0.5.

+ for object level 	
	-  ![yellow](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/f270c1f0-dc24-407a-b68b-981c7d95ad09) **yellow** (TP): these are objects common to both masks (GT, test) and validated by the given IoU threshold. 
	-  ![green](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/1a31a6c3-b4e9-4e1f-a575-19c77c282fa1) **green** (TP): these are true positives with objects that are underestimated (smaller in the test mask).
	- ![red](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/e64296ce-dc93-4e90-8cb8-24a005b8f8ab) **red** (TP): these are true positives with objects that are overestimated (larger in the test mask). 
	- ![darkgreen](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/a81f23bf-6517-4834-907a-ee6dc2aa25de) **dark green** (FN): these are false negatives, objects in the GT mask that don't match any object in test mask.
	- ![dark red](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/c8ea2dd3-3da2-4dac-8782-870ac95a9e97) **dark red** (FP): These are false positives, test mask objects that do not match any object in GT mask.
	- ![cyan](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/85686a9e-6039-4188-bbb6-a3f55f6b6513) **cyan** ( FP): These are false positives corresponding to the splitting of an object in the GT mask into several objects in the test mask. One of the objects in the test mask will be yellow, the others will necessarily be cyan.
	- ![orange](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/6cab2dc6-1f00-4473-a0f1-a41976d4c17e) **orange** (FN): These are false negatives corresponding to the merging of objects in the GT mask into a single object in the test mask, one of whose objects is validated by the given IoU threshold. One of the objects in the GT mask will be yellow, while the others will be orange.
	- ![blue](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/0598441d-b150-4927-ab1b-70dd5ff799be) **blue** (FP + FN): These are corresponding objects not validated by the given IoU threshold. This could be due to a single corresponding object having incorrect segmentation, or because an object has been split or merged with others, resulting in none of them meeting the given validation IoU threshold.
	- ![purple](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/d47ee035-b1f4-4a8a-8a4c-fae265822672) **purple** (FP): these are areas surrounding blue areas. It corresponds to the difference between the bigger object(s) and the smaller one(s).
	-   ![grey](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/c6297f0d-1f10-44ce-ae81-1b73ce9de374) **grey**: these are objects eliminated with respect of distance to border parameter. 
	-  ![black](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/3a96b802-6ff8-4dad-9a60-339965a09b83) **black**: pixels belonging to no object.
	
#### image: object_correspondance_X_truth_Y_test

![objects_correspondance_X_Truth_Y_Test](https://github.com/MultimodalImagingCenter/MiC/assets/93767992/1c4bd6fe-f25c-42db-b66d-23c27bb07ea6)

This image displays the IoUs between objects from truth mask and test mask. In abscissa, the object number (starting at zero) in truth mask and in ordinate the object number in test mask. The coordinate of each point gives the objects associated and the pixel value gives the IoU. If the value is -1, the object was removed from analysis because of closeness to border or of size limitation. 
Usually, on each row/column there should be only one bright point. If there are several, then it means that several objects have been splitted (column) or merged (row).

#### result window 1: Mask comparison results

This result table displays for each slice 
+ the information of images and slice compared
+ the parameters of distance to border and minimum size of objects
+ the number of objects in each compared image
+ for Pixel level
	* the number of pixels that are considered as TP, FP and FN
	* the 4 metrics
+ for object level (IoU = 0.5)
	* the number of objects that are considered as TP, FP and FN
	* the 4 metrics

#### result window 2: Mask comparison with IoU thresholds

This result table displays only when using varying IoU threshold option. It shows for each slice and each threshold tested a line containing:
+ the information of images and slice compared
+ the number of objects in each compared images
+ the IoU threshold used
+ the number of objects that are considered as TP, FP and FN
+ the 4 metrics

#### plot window 1: plots GT_VS_mask

This image stack displays when using the option "Object (varying IoU)" and the option "show graphs (varying IoU)". It shows, the plot of the 4 metrics with the varying IoU thresholds.

