
<!-- ## :eight_spoked_asterisk: XBD -->

# :floppy_disk: XBD

* XBD-hurricanes subset is a dataset for segmentation of buildings in hurricane-affected areas in high-resolution imagery. A dataset of high resolution (cm - m) oblique aerial imagery, labeled according to the following classes:
1. No-damage
2. Minor-damage
3. Major-damage
4. No-building

* dataset: https://arxiv.org/abs/1911.09296
* dataset citation: Ritwik Gupta, Bryce Goodman, Nirav Patel, Ricky Hosfelt, Sandra Sajeev, Eric Heim, Jigar Doshi, Keane Lucas, Howie Choset, and Matthew Gaston. Creating xbd: A dataset for assessing building damage from satellite imagery. In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) Workshops, June 2019. https://arxiv.org/abs/1911.09296

## Example labeled imagery

![formodelnoaug_ex28](https://user-images.githubusercontent.com/3596509/217091903-315455bf-6e43-42c7-ad4d-629d2e27d25e.png)
![formodelnoaug_ex58](https://user-images.githubusercontent.com/3596509/217091907-77f7e4af-00ea-4a06-ba69-4cc78c9e2991.png)
![formodelnoaug_ex76](https://user-images.githubusercontent.com/3596509/217091909-4463d029-6ddb-4614-83ec-109acd5cc320.png)


## Model for 768x768 imagery, building/no-building
* Zenodo release: https://zenodo.org/record/7613212
* model citation: Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map SegFormer models for segmentation of xBD/buildings in RGB 768x768 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7613212
* classes: 1. other, 2. building


Training curve for the best model: 

![](https://zenodo.org/record/7613212/files/xbd_building_RGB_768_v4_trainhist_7.png)

Some example validation outputs:


## Model for 768x768 imagery, building damage
* Zenodo release: https://doi.org/10.5281/zenodo.7613175
* model citation: Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map SegFormer models for segmentation of xBD/damaged buildings in RGB 768x768 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7613175
* classes: 1. no-damage, 2. minor-damage, 3. major-damage, 4. no building


Training curve for the best model: 

![](https://zenodo.org/record/7613175/files/xbd_RGB_768_v3_trainhist_7.png)

Some example validation outputs: