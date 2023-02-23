
<!-- ## :eight_spoked_asterisk: OpenEarthNet -->

# :floppy_disk: OpenEarthNet

OpenEarthNet is a dataset for generic landuse/cover segmentation of high-resolution orthomosaic imagery

Classes:

0. bareland
1. rangeland
2. development
3. road
4. tree
5. water
6. agricultural
7. building
8. nodata

## Example labeled imagery
![aachen_4_overlay](https://user-images.githubusercontent.com/3596509/217089029-688120e9-8030-4a98-948a-d90a9d38a84b.png)
![aachen_46_overlay](https://user-images.githubusercontent.com/3596509/217089036-206fd879-590f-44b9-a9d5-279fe5b9b846.png)
![abancay_11_overlay](https://user-images.githubusercontent.com/3596509/217089042-96d3d13e-a337-448a-aaac-3250a6078ef5.png)
![abancay_32_overlay](https://user-images.githubusercontent.com/3596509/217089052-9ebf878c-081c-4e58-80c2-76bd5cc887f1.png)
![accra_13_overlay](https://user-images.githubusercontent.com/3596509/217089059-108246f3-88cb-4c76-90b6-51eb7aca9d53.png)


### Model for 9-classes / 512x512 imagery
* Zenodo release: https://zenodo.org/record/7576894#.Y-FsiRzMLRY

Training curve for the best model: 

![OpenEarthMap_9class_RGB_512_v4_trainhist_24](https://user-images.githubusercontent.com/3596509/217090010-7bb247d9-b78e-467e-b03d-54c31a0d319a.png)

Some example validation outputs: 

![OpenEarthMap_9class_RGB_512_v4_val_471](https://user-images.githubusercontent.com/3596509/217090116-f794a787-9135-4b7f-a57e-4ea561c9c2db.png)
![OpenEarthMap_9class_RGB_512_v4_val_474](https://user-images.githubusercontent.com/3596509/217090122-99938524-f7ee-4eaa-bd65-2ac627bcead4.png)
![OpenEarthMap_9class_RGB_512_v4_val_475](https://user-images.githubusercontent.com/3596509/217090123-2a1fe58d-2c7d-4e30-a42b-c2e84327adfc.png)
![OpenEarthMap_9class_RGB_512_v4_val_478](https://user-images.githubusercontent.com/3596509/217090126-5bcc9801-096e-4ed2-b482-5760b0bf1265.png)
![OpenEarthMap_9class_RGB_512_v4_val_466](https://user-images.githubusercontent.com/3596509/217090130-036750d1-aeaa-4fdc-ac2b-8724c9c6297f.png)

