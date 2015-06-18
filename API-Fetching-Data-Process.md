[API Directory](https://github.com/Epicurean306/TIY-Catalog/tree/feature/curl-api/api)
* [x] **API Gymnastics**
  * [x] Got that API key!
   - [x] Key: It's a secret...
  * [x] Categories are resources, too!
   - `$ curl --get -i https://openapi.etsy.com/v2/taxonomy/categories/\?api_key\=`  
    * [x] Got _at least 1_ category!
   - `$ curl --get -i https://openapi.etsy.com/v2/categories/music\?api_key\=`
    * [x] Got _multiple_ categories...
   - `$ curl --get -i https://openapi.etsy.com/v2/categories/accessories\?api_key\=`
  * [x] And the Listings _inside_ are important...
  * [x] Get the whole Listing...
   - `$ curl --get -i https://openapi.etsy.com/v2/shops/undulatingcontours\?api_key\=`
   - `$ curl --get -i https://openapi.etsy.com/v2/shops/undulatingcontours/listings/active\?api_key\=`
    * [x] Got _at least 1_ product!
   - `$ curl --get -i https://openapi.etsy.com/v2/listings/210529014\?api_key\=`
    * [x] Got _multiple_ products...
   - `$ curl --get -i https://openapi.etsy.com/v2/listings/127552411\?api_key\=`
   - `$ curl --get -i https://openapi.etsy.com/v2/listings/210476521\?api_key\=`
  * [x] And those Images, too?
    * [x] Got the "Main Image" for 1 product...
   - `curl --get -i https://openapi.etsy.com/v2/listings/210529014/images\?api_key\=`
    * [x] Got _all_ Images for 1 product...
   - `curl --get -i https://openapi.etsy.com/v2/listings/210529014/images\?api_key\=`
    * [x] _ALL THE IMAGES!_
  * [ ] What about those Variations?
   - Our listing has a `variation value of false` (has no variations) that is why is returning a 403 rejection. Boom!
    * [ ] Got Variations for 1 product...
    * [ ] _ALL THE THINGS!_