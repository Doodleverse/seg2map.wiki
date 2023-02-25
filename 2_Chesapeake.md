
<!-- ## :eight_spoked_asterisk: Chesapeake -->

# :floppy_disk: Chesapeake Landcover

Chesapeake is a dataset for generic/coastal landuse/cover mapping on high-resolution orthomosaic imagery

Classes:

0. water
1. tree_canopy_forest
2. low_vegetation_field
3. barren land
4. impervious_other
5. impervious_road
6. no_data

## Example labeled imagery

![m_3607632_ne_18_1_naip-old-2_overlay](https://user-images.githubusercontent.com/3596509/217086954-2926c9d9-c03b-4e30-9cd6-80ec83490318.png)
![m_3707549_ne_18_1_naip-old-1_overlay](https://user-images.githubusercontent.com/3596509/217086964-77255495-169c-45c8-b621-a04307c1709b.png)
![m_3707602_sw_18_1_naip-old-0_overlay](https://user-images.githubusercontent.com/3596509/217086976-cc881667-e661-470e-a186-0cbf10c1461c.png)
![m_3707626_nw_18_1_naip-old-2_overlay](https://user-images.githubusercontent.com/3596509/217086988-752c6c70-0d66-4200-a95b-f6940cc6e373.png)

### Model for 7 classes, 512x512 imagery
* Zenodo release: https://zenodo.org/record/7576904#.Y-FnkRzMLRY

Training curve for the best model:

![ches_7class_naipRGB_512_v5_trainhist_24](https://user-images.githubusercontent.com/3596509/217083053-a0307424-e408-4456-ace1-72540b35cb19.png)

Some example validation outputs: 

![ches_7class_naipRGB_512_v5_val_367](https://user-images.githubusercontent.com/3596509/217086529-18df5d3b-5748-463c-af75-d0315b7850ef.png)
![ches_7class_naipRGB_512_v5_val_445](https://user-images.githubusercontent.com/3596509/217086535-e98a3ec8-2a22-4eaa-95f4-490bcb4269ce.png)
![ches_7class_naipRGB_512_v5_val_446](https://user-images.githubusercontent.com/3596509/217086543-30251991-12fe-4f8e-9465-65116139c41a.png)
![ches_7class_naipRGB_512_v5_val_447](https://user-images.githubusercontent.com/3596509/217086551-7424e9ee-2ab0-43c2-98bd-44c786d900ec.png)



### Segformer model for 7 classes, 512x512 imagery
* Zenodo release: https://zenodo.org/record/7677506#.Y_pdBIDMJkg
* segmentation zoo model name: `chesapeake_7class_segformer_7677506`
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map Segformer models for Chesapeake/7-class segmentation of RGB 512x512 high-res. images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7677506

Training curve for the best model:

![](https://zenodo.org/record/7677506/files/ches_7class_naipRGB_512_segformer_v3_trainhist_16.png?download=1)

Some example validation outputs: 

![ches_7class_naipRGB_512_segformer_v3_val_245](https://user-images.githubusercontent.com/3596509/221378988-8530f5ff-ef52-46b3-82d3-e29f40c2c538.png)
![ches_7class_naipRGB_512_segformer_v3_val_260](https://user-images.githubusercontent.com/3596509/221378989-6ce2daee-43e6-4476-bee6-d50542081ad9.png)
![ches_7class_naipRGB_512_segformer_v3_val_280](https://user-images.githubusercontent.com/3596509/221378990-fd2a3821-ddd0-4f7d-89d6-7e0f638e0bd9.png)
![ches_7class_naipRGB_512_segformer_v3_val_286](https://user-images.githubusercontent.com/3596509/221378993-95d4660b-6c01-47fe-9081-a2b93cd8d5b5.png)
![ches_7class_naipRGB_512_segformer_v3_val_319](https://user-images.githubusercontent.com/3596509/221378994-4d443617-5300-4be9-ba97-19754c67a5dd.png)

