
<!-- ## :eight_spoked_asterisk: AAAI-Buildings -->

# :floppy_disk: AAAI-Buildings

* AAAI-Buildings is a dataset for segmentation of buildings in hurricane-affected areas in high-resolution imagery. A dataset of high resolution (m) orthorectified aerial imagery, labeled according to the following classes:
1. Other
2. Building
3. Flooded Building

* dataset: https://github.com/FrontierDevelopmentLab/multi3net
* dataset citation: Rudner, T. G. J.; Rußwurm, M.; Fil, J.; Pelich, R.; Bischke, B.; Kopačková, V.; Biliński, P. Segmenting Flooded Buildings via Fusion of Multiresolution, Multisensor, and Multitemporal Satellite Imagery. In AAAI 2019. https://arxiv.org/pdf/1812.01756.pdf

## Example labeled imagery

![formodelnoaug_ex1](https://user-images.githubusercontent.com/3596509/221050310-9d525298-d06c-4499-8c1b-32b3b815e8d1.png)
![formodelnoaug_ex14](https://user-images.githubusercontent.com/3596509/221050320-5c5eefcc-b804-4598-90d2-37064a91b902.png)
![formodelnoaug_ex27](https://user-images.githubusercontent.com/3596509/221050326-f25f5de7-4b9c-47ae-a5fb-e106264ad657.png)
![formodelnoaug_ex51](https://user-images.githubusercontent.com/3596509/221050330-56e7b8b4-3b0a-402e-bd67-0b08ec8aba32.png)
![formodelnoaug_ex64](https://user-images.githubusercontent.com/3596509/221050341-3f5fb7a8-29c1-4b1d-a76d-8d8b665e4458.png)


## Model for 1024x1024 imagery, building/no-building
* Zenodo release: https://doi.org/10.5281/zenodo.7607895
* model citation: Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for segmentation of buildings of RGB 1024x1024 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7607895
* Classes:
1. Other
2. Building

Training curve for the best model: 

![](https://zenodo.org/record/7622733/files/aaai_flood_RGB_1024_v1_trainhist_7.png)

Some example validation outputs:

![aaai_RGB_1024_v1_val_92](https://user-images.githubusercontent.com/3596509/221050547-95e238bf-35b2-4336-906c-c0ca84202765.png)
![aaai_RGB_1024_v1_val_103](https://user-images.githubusercontent.com/3596509/221050556-3cf0f4a5-601b-4a42-9055-d14f429afe6e.png)
![aaai_RGB_1024_v1_val_114](https://user-images.githubusercontent.com/3596509/221050563-d1d05884-e1d8-4277-bf9b-a80749f46d28.png)
![aaai_RGB_1024_v1_val_125](https://user-images.githubusercontent.com/3596509/221050569-8934af98-5a0d-4951-8bc3-c4b17cfe35a2.png)
![aaai_RGB_1024_v1_val_136](https://user-images.githubusercontent.com/3596509/221050578-78728241-c9a5-48f8-b11a-fbb57480ac99.png)



## Model for 1024x1024 imagery, flooded-building/other
* Zenodo release: https://doi.org/10.5281/zenodo.7622733
* model citation: Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Res-UNet models for segmentation of AAAI/flooded buildings in RGB 1024x1024 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7622733
* Classes:
1. Other
2. Flooded Building

Training curve for the best model: 

![](https://zenodo.org/record/7622733/files/aaai_flood_RGB_1024_v1_trainhist_7.png)

Some example validation outputs:

![aaai_flood_RGB_1024_v1_val_68](https://user-images.githubusercontent.com/3596509/221050781-7d5bc482-766f-4bc4-9ff8-8a202074e496.png)
![aaai_flood_RGB_1024_v1_val_71](https://user-images.githubusercontent.com/3596509/221050788-92668eb5-b69b-4b67-82bc-890f0f681c8b.png)
![aaai_flood_RGB_1024_v1_val_89](https://user-images.githubusercontent.com/3596509/221050793-0b0ea3c1-12ed-4567-b86c-fd8d54d669aa.png)
![aaai_flood_RGB_1024_v1_val_92](https://user-images.githubusercontent.com/3596509/221050799-74ad1d3d-7992-4012-80b2-69efd814e87a.png)
![aaai_flood_RGB_1024_v1_val_136](https://user-images.githubusercontent.com/3596509/221050802-9ce9789a-5f1e-4d04-bd40-db79c9a7c4f8.png)


