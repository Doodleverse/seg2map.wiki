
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

![xbd_building_RGB_768_v4_val_93](https://user-images.githubusercontent.com/3596509/221050056-9053fe54-a49c-40f5-8207-5ae5bd5f6a91.png)
![xbd_building_RGB_768_v4_val_97](https://user-images.githubusercontent.com/3596509/221050059-eda3f4c1-0210-4576-a812-dd57e27882d9.png)
![xbd_building_RGB_768_v4_val_104](https://user-images.githubusercontent.com/3596509/221050062-77ec821f-47d4-4097-9fa9-591da88d8c5f.png)
![xbd_building_RGB_768_v4_val_132](https://user-images.githubusercontent.com/3596509/221050063-7536f401-8356-4660-a170-2b510eeeffec.png)
![xbd_building_RGB_768_v4_val_137](https://user-images.githubusercontent.com/3596509/221050064-008c5a9c-e8f7-43a0-a6a5-2cb4f0139b42.png)


## Model for 768x768 imagery, building damage
* Zenodo release: https://doi.org/10.5281/zenodo.7613175
* model citation: Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map SegFormer models for segmentation of xBD/damaged buildings in RGB 768x768 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7613175
* classes: 1. no-damage, 2. minor-damage, 3. major-damage, 4. no building


Training curve for the best model: 

![](https://zenodo.org/record/7613175/files/xbd_RGB_768_v3_trainhist_7.png)

Some example validation outputs:

![xbd_RGB_768_v3_val_73](https://user-images.githubusercontent.com/3596509/221049903-a967131a-347b-4921-9cf2-6855eaf59d79.png)
![xbd_RGB_768_v3_val_84](https://user-images.githubusercontent.com/3596509/221049906-73fab961-2842-441b-934c-ee90b06d0086.png)
![xbd_RGB_768_v3_val_112](https://user-images.githubusercontent.com/3596509/221049914-c5d53b26-0561-441d-8d99-8d87844c2b11.png)
![xbd_RGB_768_v3_val_113](https://user-images.githubusercontent.com/3596509/221049918-52597fac-09ab-4e57-9276-bf2350c7ac98.png)
![xbd_RGB_768_v3_val_127](https://user-images.githubusercontent.com/3596509/221049921-559066bc-7f57-4ee0-a6d4-814070111e47.png)


