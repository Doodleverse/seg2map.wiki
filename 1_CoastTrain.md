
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



