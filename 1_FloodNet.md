
<!-- ## :eight_spoked_asterisk: FloodNet -->

# :floppy_disk: FloodNet

FloodNet is a dataset of very high resolution (cm) Uncrewed Aerial Vehicle (UAV) imagery, labeled according to the following classes:
1. Background
2. Building-flooded
3. Building-non-flooded
4. Road-flooded
5. Road-non-flooded
6. Water
7. Tree
8. Vehicle
9. Pool
10. Grass

## Example labeled imagery

![6287_overlay](https://user-images.githubusercontent.com/3596509/217070936-bb85efe4-efd0-4190-8dd8-4a5d0f5d94c5.png)
![6411_overlay](https://user-images.githubusercontent.com/3596509/217070947-2b99811e-3808-4ce0-989f-5c3b0a9d8367.png)
![6466_overlay](https://user-images.githubusercontent.com/3596509/217070960-aba84ae1-3240-4eb9-a8cb-98e78920a81a.png)

#### Model for 768x512 imagery
* Zenodo release: https://zenodo.org/record/7566810#.Y-FljxzMLRY

Training curve for the best model: 

![floodnet_resunet_v13_trainhist_24](https://user-images.githubusercontent.com/3596509/217071130-6b7cbd3c-3896-437f-ab0d-76dc67ff87c4.png)

Some example validation outputs:
![floodnet_resunet_v13_val_356](https://user-images.githubusercontent.com/3596509/217071627-f29c2d7d-1aee-458a-866a-80e7571850a4.png)
![floodnet_resunet_v13_val_424](https://user-images.githubusercontent.com/3596509/217071714-435d96ab-9517-4ab2-81df-ca54a8a20369.png)
![floodnet_resunet_v13_val_469](https://user-images.githubusercontent.com/3596509/217071718-b3211dff-0996-465f-8df1-06adce574d21.png)


#### Model for 1024x768 imagery
* Zenodo release: https://zenodo.org/record/7566797#.Y-FlkRzMLRY

Training curve for the best model:
![floodnet_resunet_v4_trainhist_8](https://user-images.githubusercontent.com/3596509/217072040-570635f4-cde4-493c-b4a9-64e1fbdbda44.png)

Some example validation outputs:
![floodnet_resunet_v4_val_14](https://user-images.githubusercontent.com/3596509/217072294-73815123-49d1-483f-a813-a6b60cc70846.png)
![floodnet_resunet_v4_val_114](https://user-images.githubusercontent.com/3596509/217072298-0f8e964e-a574-4f14-b8db-7fd0a6c6475f.png)
![floodnet_resunet_v4_val_128](https://user-images.githubusercontent.com/3596509/217072302-ecd6d082-0594-43c7-b5d9-0f881db3c2ae.png)

