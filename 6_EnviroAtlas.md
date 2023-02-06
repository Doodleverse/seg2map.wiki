
<!-- ## :eight_spoked_asterisk: EnviroAtlas -->

# :floppy_disk: EnviroAtlas

EnviroAtlas is a dataset for generic landuse/cover segmentation of high-resolution orthomosaic/satellite imagery

Classes:

0. nodata
1. water
2. impervious
3. barren
4. trees
5. herbaceous
6. shrubland

## Example labeled imagery

![3009726_sw_a_naip-3_overlay](https://user-images.githubusercontent.com/3596509/217091134-a5a74c7d-4ad8-4898-9373-c09dcac57bb0.png)
![3009742_nw_a_naip-3_overlay](https://user-images.githubusercontent.com/3596509/217091145-170a1652-b3cf-4518-957a-179b978a6063.png)
![3311117_nw_a_naip-0_overlay](https://user-images.githubusercontent.com/3596509/217091151-0511ab3f-e5c8-4b06-a809-531b7b1a8034.png)
![3311223_se_a_naip-0_overlay](https://user-images.githubusercontent.com/3596509/217091153-30ad000e-82da-404e-8ba7-2eda6f73b2d5.png)
![4008040_ne_a_naip-3_overlay](https://user-images.githubusercontent.com/3596509/217091157-9626fc8c-3004-4c5b-ae1f-ef9642975261.png)
![4008040_sw_a_naip-1_overlay](https://user-images.githubusercontent.com/3596509/217091166-d4838ea5-4569-4f75-8820-a6acc0ea1bae.png)


### Models for 6-class / 512x512 imagery
* Zenodo release: https://zenodo.org/record/7576909#.Y-FvcxzMLRY

Training curve for the best model:

![enviroatlas_1m_RGB_512_v1_trainhist_24](https://user-images.githubusercontent.com/3596509/217091206-2a7d5175-d31a-46fc-8684-47e952043b65.png)

Some example validation outputs:

![enviroatlas_1m_RGB_512_v1_val_429](https://user-images.githubusercontent.com/3596509/217091377-9e0a13a0-ce65-42d0-9780-f4eacab1a2a5.png)
![enviroatlas_1m_RGB_512_v1_val_433](https://user-images.githubusercontent.com/3596509/217091380-07e5c0db-8e8a-4cf7-9184-7f49ff3103d3.png)
![enviroatlas_1m_RGB_512_v1_val_449](https://user-images.githubusercontent.com/3596509/217091382-0885de98-cfaa-4b0c-8375-4c7f028c6aeb.png)
![enviroatlas_1m_RGB_512_v1_val_394](https://user-images.githubusercontent.com/3596509/217091375-5be0036a-fb0a-4737-ae5e-6a8b73ca5148.png)


