1)  Get all Product SKU and Variation using below end point service
    Web Service : ProductData
    Endpoint Service:https://services.starline.com/CustomerProductDataService/CustomerProductDataService.svc
    Operation : getProductSellable
    
    Request :
    <GetProductSellableRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/">
    <wsVersion xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">1.0.0</wsVersion>
    <id xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">OfficeBeacon</id>
    <password xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">4C399C2B-C4F3-42DF-8EEE-837E31A3755B</password>
    <isSellable xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">1</isSellable>
</GetProductSellableRequest>

Response : 

<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header />
  <s:Body xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <GetProductSellableResponse xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/">
      <ProductSellableArray>
        <ProductSellable>
          <productId xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">BG292</productId>
          <partId xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">BG292-34-00</partId>
        </ProductSellable>
        <ProductSellable>
          <productId xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">BG292</productId>
          <partId xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">BG292-42-00</partId>
        </ProductSellable>
	  </ProductSellableArray>
    </GetProductSellableResponse>
  </s:Body>
</s:Envelope>

2) Get Product data using partId (Product SKU)

Web Service : ProductData
Endpoint Service : https://services.starline.com/CustomerProductDataService/CustomerProductDataService.svc
Operation : getProduct

Request :
<GetProductRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/">
  <wsVersion xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">1.0.0</wsVersion>
  <id xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">OfficeBeacon</id>
  <password xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">4C399C2B-C4F3-42DF-8EEE-837E31A3755B</password>
  <localizationCountry xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">US</localizationCountry>
  <localizationLanguage xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">en</localizationLanguage>
  <productId xmlns="http://www.promostandards.org/WSDL/ProductDataService/1.0.0/SharedObjects/">BG292</productId>
</GetProductRequest>

Response : 

Get Product response for requested product


3) Get Product Media (Image,video,audio,Document) using partId (Product SKU)

Web Service : Media Content
Endpoint Service : https://services.starline.com/MediaContentService/MediaContentService.svc
Operation : getMediaContent

Request :

<GetMediaContentRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/">
  <wsVersion xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/SharedObjects/">1.0.0</wsVersion>
  <id xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/SharedObjects/">OfficeBeacon</id>
  <password xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/SharedObjects/">4C399C2B-C4F3-42DF-8EEE-837E31A3755B</password>
  <cultureName xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/SharedObjects/">Null</cultureName>
  <mediaType xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/SharedObjects/">Image</mediaType>
  <productId xmlns="http://www.promostandards.org/WSDL/MediaService/1.0.0/SharedObjects/">BG292</productId>
</GetMediaContentRequest>

Response : 

Get Product Media response for requested product


4) Get Fob Points

Web Service : Product Pricing and Configuration
Endpoint Service : https://services.starline.com/ppc/PricingAndConfiguration.svc
Operation : getFobPoints

Request :

<GetFobPointsRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/">
  <wsVersion xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">1.0.0</wsVersion>
  <id xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">OfficeBeacon</id>
  <password xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">4C399C2B-C4F3-42DF-8EEE-837E31A3755B</password>
  <productId xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">BG292</productId>
  <localizationCountry xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">US</localizationCountry>
  <localizationLanguage xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">en</localizationLanguage>
</GetFobPointsRequest>




Response : Get Product FOB response for requested product

<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header />
  <s:Body xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <GetFobPointsResponse xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/">
      <FobPointArray>
        <FobPoint>
          <fobId xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">1</fobId>
          <fobCity>Grand Island</fobCity>
          <fobState>NY</fobState>
          <fobPostalCode xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">14072</fobPostalCode>
          <fobCountry>US</fobCountry>
          <CurrencySupportedArray>
            <CurrencySupported>
              <currency xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">USD</currency>
            </CurrencySupported>
          </CurrencySupportedArray>
          <ProductArray>
            <Product>
              <productId xmlns="http://www.promostandards.org/WSDL/PricingAndConfiguration/1.0.0/SharedObjects/">BG292</productId>
            </Product>
          </ProductArray>
        </FobPoint>
      </FobPointArray>
    </GetFobPointsResponse>
  </s:Body>
</s:Envelope>