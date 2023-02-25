
<!-- ## :eight_spoked_asterisk: Coast Train -->

# :floppy_disk: Coast Train

Coast Train is a dataset for segmentation of images of coastal environments

## Example labeled imagery:
![2018-09-PelicanIsland-ortho-rgb-5cm_05_01_ID3_overlay](https://user-images.githubusercontent.com/3596509/217079091-0408af7b-59ad-414f-8509-2707d3322b12.png)
![chunk1_m_2808028_nw_17_1_20151017_multiband_canaveral_site116_ID3_overlay](https://user-images.githubusercontent.com/3596509/217079094-80e9a4a4-4c31-408d-baf9-0a2b5a95e8a9.png)
![chunk1_m_3211714_se_11_1_20100503_multiband_ID1_overlay](https://user-images.githubusercontent.com/3596509/217079097-2501ebcb-47e5-438a-96eb-1f8020fbae1e.png)
![chunk1_m_4107022_nw_19_060_20180817_multiband_cape_cod_site191_ID3_overlay](https://user-images.githubusercontent.com/3596509/217079100-fb8d8cb4-df98-481c-b2f1-9cbdf5b83643.png)


#### 2-class / Orthomosaic + NAIP imagery
* Zenodo release: https://zenodo.org/record/7574784#.Y-FkUxzMLRY

Classes:
0. water
1. other

Training curve for the best model:

![ct_ortho_all_water_768_v6_trainhist_18](https://user-images.githubusercontent.com/3596509/217078566-a6720f16-7712-40f2-8844-94ff874e7161.png)

Some example validation outputs: 

![ct_ortho_all_water_768_v6_val_248](https://user-images.githubusercontent.com/3596509/217078906-5c9b3e06-d773-4ba2-8018-f69cde7fc012.png)
![ct_ortho_all_water_768_v6_val_287](https://user-images.githubusercontent.com/3596509/217078908-af41db1a-ccf7-4d14-9c09-8c4b202f43d6.png)
![ct_ortho_all_water_768_v6_val_311](https://user-images.githubusercontent.com/3596509/217078912-f59b6464-ba6a-4aeb-adcf-e87115dc7ca4.png)
![ct_ortho_all_water_768_v6_val_322](https://user-images.githubusercontent.com/3596509/217078915-6d0385fc-210b-451a-a954-fa1957ee9958.png)


#### 5-class / NAIP imagery
* Zenodo release: https://zenodo.org/record/7566992#.Y-FkURzMLRY

Classes:
0. water
1. whitewater
2. sediment
3. bare terrain
4. other terrain

Training curve for the best model:

![ct_NAIP_5class_768_v5_trainhist_17](https://user-images.githubusercontent.com/3596509/217079577-4e5189cb-a89b-41fc-a2c6-de0e5ef2256a.png)


Some example validation outputs: 

![ct_NAIP_5class_768_v5_val_243](https://user-images.githubusercontent.com/3596509/217079711-7511ee9f-4127-447b-947b-9500bca5c0d7.png)
![ct_NAIP_5class_768_v5_val_245](https://user-images.githubusercontent.com/3596509/217079716-a8080834-27e8-4eb4-8003-bf30a779c94f.png)
![ct_NAIP_5class_768_v5_val_262](https://user-images.githubusercontent.com/3596509/217079717-8c0491d6-fcdc-4ca2-a84d-cdb8df1fa96e.png)
![ct_NAIP_5class_768_v5_val_273](https://user-images.githubusercontent.com/3596509/217079719-f24b8b97-32df-4b44-bf41-93364f136881.png)


#### 5-class SegFormer model / NAIP imagery
* Zenodo release: https://zenodo.org/record/7641708#.Y_pdB4DMJkg
* segmentation zoo model name: `orthoCT_5class_segformer_7641708`
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map SegFormer models for CoastTrain/5-class segmentation of RGB 768x768 NAIP images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7641708

Classes:
0. water
1. whitewater
2. sediment
3. bare terrain
4. other terrain

Training curve for the best model:

![](https://zenodo.org/record/7641708/files/ct_NAIP_5class_768_segformer_v3_trainhist_7.png)

Some example validation outputs: 

![ct_NAIP_5class_768_segformer_v3_val_55](https://user-images.githubusercontent.com/3596509/221378910-f0c79b72-0b08-43f2-99fe-eb20137672d7.png)
![ct_NAIP_5class_768_segformer_v3_val_60](https://user-images.githubusercontent.com/3596509/221378911-88c3d1ad-6356-45dd-9404-9d77d3b001bd.png)
![ct_NAIP_5class_768_segformer_v3_val_79](https://user-images.githubusercontent.com/3596509/221378912-35a21d60-74f4-4009-9c04-174e2dea2cbe.png)
![ct_NAIP_5class_768_segformer_v3_val_117](https://user-images.githubusercontent.com/3596509/221378913-37667218-5603-4aeb-9f5a-c8a0ef796814.png)
![ct_NAIP_5class_768_segformer_v3_val_121](https://user-images.githubusercontent.com/3596509/221378915-5f2b87c7-2453-41b4-8664-aa4941a3140d.png)


#### 8-class / NAIP imagery
* Zenodo release: https://zenodo.org/record/7570583#.Y-FkUhzMLRY

Classes:
0. water
1. whitewater
2. sediment
3. other_bare_natural_terrain
4. marsh_vegetation
5. terrestrial_vegetation
6. agricultural
7. development

Training curve for the best model:

![ct_NAIP_8class_768_v5_trainhist_16](https://user-images.githubusercontent.com/3596509/217079855-49b198b8-39a2-405b-b85e-a13eae32a9a9.png)

Some example validation outputs: 

![ct_NAIP_8class_768_v5_val_246](https://user-images.githubusercontent.com/3596509/217080064-0a87a523-3009-4f97-b8ae-479b5db531c2.png)
![ct_NAIP_8class_768_v5_val_256](https://user-images.githubusercontent.com/3596509/217080070-c9d39baf-a377-4b5f-a035-75a909d34461.png)
![ct_NAIP_8class_768_v5_val_262](https://user-images.githubusercontent.com/3596509/217080072-4a5f3c58-481a-4df5-bf05-91f8152dcc3c.png)
![ct_NAIP_8class_768_v5_val_283](https://user-images.githubusercontent.com/3596509/217080076-53c689be-6a2d-4bf3-9cc0-4dad63509df8.png)

#### 8-class SegFormer model / NAIP imagery
* Zenodo release: https://doi.org/10.5281/zenodo.7641724
* segmentation zoo model name: `orthoCT_8class_segformer_7641724`
* Buscombe, Daniel. (2023). Doodleverse/Segmentation Zoo/Seg2Map SegFormer models for CoastTrain/8-class segmentation of RGB 768x768 NAIP images (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7641724

Classes:
0. water
1. whitewater
2. sediment
3. other_bare_natural_terrain
4. marsh_vegetation
5. terrestrial_vegetation
6. agricultural
7. development

Training curve for the best model:

![](https://zenodo.org/record/7641724/files/ct_NAIP_8class_768_segformer_v3_trainhist_7.png)

Some example validation outputs: 

![ct_NAIP_8class_768_segformer_v3_val_51](https://user-images.githubusercontent.com/3596509/221378780-bc1755f0-47ae-4395-b5d3-83a0d1c64c05.png)
![ct_NAIP_8class_768_segformer_v3_val_58](https://user-images.githubusercontent.com/3596509/221378781-23fa056c-a2c4-4dbd-8b8b-c1b644700136.png)
![ct_NAIP_8class_768_segformer_v3_val_68](https://user-images.githubusercontent.com/3596509/221378782-f471b7d3-08d4-4843-875e-b66f3123122f.png)
![ct_NAIP_8class_768_segformer_v3_val_77](https://user-images.githubusercontent.com/3596509/221378784-147b3c31-90ed-4fa8-9b84-c150d27faa15.png)
![ct_NAIP_8class_768_segformer_v3_val_79](https://user-images.githubusercontent.com/3596509/221378786-51bafc54-357f-4f51-a365-5a6a6318df6c.png)
![ct_NAIP_8class_768_segformer_v3_val_99](https://user-images.githubusercontent.com/3596509/221378787-00ac0f6d-7856-43bb-8dc9-f1b561320fed.png)


