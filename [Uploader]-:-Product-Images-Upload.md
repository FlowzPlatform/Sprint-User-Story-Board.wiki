## **Product Image Upload**

Supplier should be able to upload product images for products.

## ***Flow diagram for Product Image Upload***
![Flow Diagram](https://res.cloudinary.com/flowz/raw/upload/v1521628495/product-doc/Image_Upload.png)

## ***Layouts***
* In Image upload Tab user can able to Image CSV file with Next and Abort button as below wire-frame
![Image Upload](https://res.cloudinary.com/flowz/raw/upload/v1521632022/product-doc/image_upload_1.png)
* when user click on Next Button Mass file upload option will be appear as below
![image upload](https://res.cloudinary.com/flowz/raw/upload/v1521630294/product-doc/Image_upload_2.png)

* Reference link for Mass file upload (https://dior.ics.muni.cz/~makub/massupload.html)

## ***Development Part***
* after Image CSV upload user can click on Next button then Image upload view will be visible with Back button and CSV upload and Field mapping should be hide. so user can able to upload image
* Click on Back button then Image upload view will be hide with Back button and CSV upload and Field mapping should be visible.
* List all Images which are available in Image CSV and upload only available files
* use file upload for socket
* use cloudinary api for file upload on cloudincary
* when file upload in cloudinary file path should be bind with ImportTrackerId. 
  for example 
  * [1] product_images/[import_tracker_id]/image_name.jpg
  * [2] product_images/[import_tracker_id]/image1_name.jpg
* after file upload we get cloudinary URL as response. 
* save image response URL in image upload CSV data object 
  * for example
  * `
  {
    sku:xyz,
    color_1:red,
    web_image_1:80-67009-frosted.jpg
    Image_Color_Code_1:'#423322',
    url_1:http://res.cloudinary.com/product_images/[import_tracker_id]/80-67009-frosted.jpg,
    color_2:granite,
    web_image_2:80-67009-granite.jpg,
    Image_Color_Code_2:'#423322',
    url_2:http://res.cloudinary.com/product_images/[import_tracker_id]/80-67009-granite.jpg
  }
 `
