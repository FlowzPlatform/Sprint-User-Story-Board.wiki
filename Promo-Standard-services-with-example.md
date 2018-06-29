Steps:

-  Go to https://services.promostandards.org/webserviceValidator/home

- We have implemeted 8 operations for the 3 web services

1. Product Pricing and Configuration (https://api.flowzqa.tk/promoapi/PricingAndConfiguration.wsdl)

2. ProductData (https://api.flowzqa.tk/promoapi/ProductDataService.wsdl)

3. Media Content (https://api.flowzqa.tk/promoapi/MediaContentService.wsdl)

- Following are the example that you can use on qa link

- Have to pass username and password in request (in response user (supplier) will get the the vid)
- Using that vid (internally) user (supplier) can access all the promostandard services,by passing the parameters as per promostandard rules.

1) Get all Product SKU using below end point service

Web Service : ProductData
Endpoint Service : https://api.flowzqa.tk/promoapi/ProductDataService.wsdl
Operation : getProductSellable




<GetProductSellableRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/">
  <wsVersion xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">1.0.0</wsVersion>
  <id xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">ektakaur@officebrain.com</id>
  <password xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">123456</password>
  <!--<productId xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">Null</productId>
  <partId xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">Null</partId>-->
  <isSellable xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">1</isSellable>
</GetProductSellableRequest>

2) Get Product data using partId (Product SKU)

Web Service : ProductData
Endpoint Service : https://api.flowzqa.tk/promoapi/ProductDataService.wsdl?wsdl
Operation : getProduct


<GetProductRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/">
  <wsVersion xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">1.0.0</wsVersion>
  <id xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">ektakaur@officebrain.com</id>
  <password xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">123456</password>
  <localizationCountry xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">US</localizationCountry>
  <localizationLanguage xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">en</localizationLanguage>
  <productId xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">43210</productId>
  <partId xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/"></partId>
</GetProductRequest>

Response Parameters value

ProductMarketingPoint = features
ProductKeyword = search_keyword
ProductCategory = categories
color = attributes.colors
productDimension = shippingPackageArray = shipping

packageType = packaging_type
productBrand = linename

3) Get Product Available location

Web Service : Product Pricing and Configuration
Endpoint Service : https://api.flowzqa.tk/promoapi/PricingAndConfiguration.wsdl
Operation : getAvailableLocation

<GetAvailableLocationsRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/">
  <wsVersion xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">1.0.0</wsVersion>
  <id xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">ektakaur@officebrain.com</id>
  <password xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">123456</password>
  <productId xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">43210</productId>
  <localizationCountry xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">US</localizationCountry>
  <localizationLanguage xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">en</localizationLanguage>
</GetAvailableLocationsRequest>


In response we’ll get locationName and locationId.

locationName = imprint position of product
locationId =  locationName and locationId saved in DB and as per the imprint position name we’ll get locationId

4) Get Fob Points

Web Service : Product Pricing and Configuration
Endpoint Service : https://api.flowzqa.tk/promoapi/PricingAndConfiguration.wsdl 
Operation : getFobPoints

<GetFobPointsRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/">
  <wsVersion xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">1.0.0</wsVersion>
  <id xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">ektakaur@officebrain.com</id>
  <password xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">123456</password>
  <productId xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">43210</productId>
  <localizationCountry xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">US</localizationCountry>
  <localizationLanguage xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">en</localizationLanguage>
</GetFobPointsRequest>



5) Get Product Decoration color using location id   

Web Service : Product Pricing and Configuration
Endpoint Service : https://api.flowzqa.tk/promoapi/PricingAndConfiguration.wsdl 
Operation : getDecorationColors
 

<GetDecorationColorsRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/">
  <wsVersion xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">1.0.0</wsVersion>
  <id xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">ektakaur@officebrain.com</id>
  <password xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">123456</password>
  <locationId xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">1</locationId>
  <productId xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">43210</productId>
  <!--<decorationId xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/"></decorationId>-->
  <localizationCountry xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">US</localizationCountry>
  <localizationLanguage xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">en</localizationLanguage>
</GetDecorationColorsRequest>

Response Parameters value

Colors = attributes.colors 
fullColor = imprint_data.full_color
pmsMatch  = imprint_data.is_pms_color_allow
decorationName = imprint_data.imprint_method
 
6) Get Product Charges   

Web Service : Product Pricing and Configuration
Endpoint Service : https://api.flowzqa.tk/promoapi/PricingAndConfiguration.wsdl
Operation : getAvailableCharges
 
<GetAvailableChargesRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/">
  <wsVersion xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">1.0.0</wsVersion>
  <id xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">ektakaur@officebrain.com</id>
  <password xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">123456</password>
  <productId xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">43210</productId>
  <localizationCountry xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">US</localizationCountry>
  <localizationLanguage xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">en</localizationLanguage>
</GetAvailableChargesRequest>


7) Get Product pricing

Web Service : Product Pricing and Configuration
Endpoint Service : https://api.flowzqa.tk/promoapi/PricingAndConfiguration.wsdl
Operation : getConfigurationAndPricing

priceType : Customer, List, Net
configurationType : Blank, Decorated
 

<GetConfigurationAndPricingRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/">
  <wsVersion xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">1.0.0</wsVersion>
  <id xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">ektakaur@officebrain.com</id>
  <password xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">123456</password>
  <productId xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">43210</productId>
  <currency xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">USD</currency>
  <fobId xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">91744</fobId>
  <priceType xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">Customer</priceType>
  <localizationCountry xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">US</localizationCountry>
  <localizationLanguage xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">en</localizationLanguage>
  <configurationType xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">Decorated</configurationType>
</GetConfigurationAndPricingRequest>

8) Get Product Media (Image,video,audio,Document) using partId (Product SKU)

Web Service : Media Content
Endpoint Service : https://api.flowzqa.tk/promoapi/MediaContentService.wsdl 
Operation : getMediaContent
mediaType :  Image,video,audio,Document

<GetMediaContentRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/">
  <wsVersion xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/SharedObjects/">1.1.0</wsVersion>
  <id xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/SharedObjects/">ektakaur@officebrain.com</id>
  <password xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/SharedObjects/">123456</password>
  <cultureName xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/SharedObjects/">Null</cultureName>
  <mediaType xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/SharedObjects/">Image</mediaType>
  <productId xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/SharedObjects/">43210</productId>
</GetMediaContentRequest>


Reference Link:

https://services.promostandards.org/webserviceValidator/home
https://promostandards.org/service/overview/