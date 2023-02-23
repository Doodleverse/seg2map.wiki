
<!-- ## :eight_spoked_asterisk: DeepGlobe -->

# :floppy_disk: DeepGlobe

DeepGlobe is a dataset for generic landuse/cover segmentation of high-resolution orthomosaic/satellite imagery

Classes:

0. urban
1. agricultural
2. rangeland
3. forest
4. water
5. bare
6. unknown

## Example labeled imagery

![6399_sat_overlay](https://user-images.githubusercontent.com/3596509/217089605-4b787174-613d-433b-968b-b97534364788.png)
![10452_sat_overlay](https://user-images.githubusercontent.com/3596509/217089609-1d311b78-6ee7-4a19-a7eb-bd1baeaff029.png)
![15573_sat_overlay](https://user-images.githubusercontent.com/3596509/217089613-b3752ed5-b500-4b40-9e9b-b209e6eb61ac.png)
![28935_sat_overlay](https://user-images.githubusercontent.com/3596509/217089616-00016613-e0b5-4804-bac4-52f7aa792495.png)
![33573_sat_overlay](https://user-images.githubusercontent.com/3596509/217089618-5e4cd93d-6395-4cbd-b24a-2d3616dc320b.png)


### 512x512 imagery
* Zenodo release: https://zenodo.org/record/7576898#.Y-FtUBzMLRY

Training curve for the best model:

![deepglobe_naipRGB_512_v6_trainhist_24](https://user-images.githubusercontent.com/3596509/217090327-a1ccb56f-b61b-4896-b496-f6d2f02aa2aa.png)

Some example validation outputs:

![deepglobe_naipRGB_512_v6_val_324](https://user-images.githubusercontent.com/3596509/217090454-a88524fc-80ad-4a8b-ab2d-f4d5a5eef07a.png)
![deepglobe_naipRGB_512_v6_val_288](https://user-images.githubusercontent.com/3596509/217090456-d51c3bed-dc63-4b6f-854b-237214e14dfb.png)
![deepglobe_naipRGB_512_v6_val_294](https://user-images.githubusercontent.com/3596509/217090457-44356043-6458-4fe6-9712-47e44df65a99.png)
![deepglobe_naipRGB_512_v6_val_306](https://user-images.githubusercontent.com/3596509/217090459-e5336fc3-3751-4632-988f-7d0485b038cf.png)
![deepglobe_naipRGB_512_v6_val_309](https://user-images.githubusercontent.com/3596509/217090461-232692ca-6c58-4dcc-9a30-9089fd713962.png)
