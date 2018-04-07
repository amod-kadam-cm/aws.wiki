# Lab - Setting up CloudFront

Follow the instructions provided at [https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.html](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.html)

# Lab - Serving Private Content

**Example 1 : Default configuration**
[http://d2nclhk5vlo5tv.cloudfront.net/images/elephent_head_mahabaleshwar.jpg](http://d2nclhk5vlo5tv.cloudfront.net/images/elephent_head_mahabaleshwar.jpg)

**Example 2: Signed URL configuration**

URL is configured to be used only with signed URLS [http://d2nclhk5vlo5tv.cloudfront.net/elephent_head_mahabaleshwar.jpg]
(http://d2nclhk5vlo5tv.cloudfront.net/elephent_head_mahabaleshwar.jpg)

**Example 3: CDN Only Configuration**

`http://d2nclhk5vlo5tv.cloudfront.net/imagescdnonly/madhur_coloring.jpg`

However it cannot be accessed using S3 URL

`https://s3.amazonaws.com/temp.amod.kadam.vz/imagescdnonly/madhur_coloring.jpg`

This configuration is done using Cloud Front Origin Access Identity

# Lab - Customizing Error Pages

The following link displays custom error response page - [http://cloudmanthan.info/indx.html](http://cloudmanthan.info/indx.html)

## Lab - Creating Signed URLs

Utility class for generating pre-signed URLs for serving private CloudFront content. All dates must be in UTC. Use Calendar to set the timezone specifically before converting to a Date object, or else use DateUtils to turn a UTC date String into a Date object.

` Protocol protocol = Protocol.http;`

 `String distributionDomain = "d1b2c3a4g5h6.cloudfront.net";`

 `File privateKeyFile = new File("/path/to/cfcurlCloud/rsa-private-key.pem");`

 `String s3ObjectKey = "a/b/images.jpeg";`

 `String keyPairId = "APKAJCEOKRHC3XIVU5NA";`

 `Date dateLessThan = DateUtils.parseISO8601Date("2012-11-14T22:20:00.000Z");`

 `Date dateGreaterThan = DateUtils.parseISO8601Date("2011-11-14T22:20:00.000Z");`

 `String ipRange = "192.168.0.1/24";`

 `String url1 = CloudFrontUrlSigner.getSignedURLWithCannedPolicy(`
              `protocol, distributionDomain, privateKeyFile,`
              `s3ObjectKey, keyPairId, dateLessThan);`

 `String url2 = CloudFrontUrlSigner.getSignedURLWithCustomPolicy(`
              `protocol, distributionDomain, privateKeyFile,`
              `s3ObjectKey, keyPairId, dateLessThan,`
              `dateGreaterThan, ipRange);`

Refer documentation [https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-trusted-signers.html](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-trusted-signers.html)

# Cookie Support

You can now customize or personalize the dynamic content that you deliver to your users. You can now tell CloudFront to forward some or all of the HTTP cookies that it receives as part of a request to your custom origin server. Once you have done this for a particular distribution, CloudFront will use the forwarded cookie values as part of the key that it uses to identify a unique object in its cache.

Let’s say that you use a cookie called USERID to identify a particular user to your application and that your application uses this cookie to customize the images that it delivers to the user. After you tell CloudFront to pass the USERID cookie to your origin server (possibly running on an EC2 instance), the origin server can inspect subsequent requests and customize its responses accordingly. For example, it could watermark all returned images with the user’s name (“Customized for Jeff”). These customized images would be cached by CloudFront. This will speed access and will reduce the load on the origin server.

# Query String Support

It is possible to configure Amazon CloudFront to use only a specific set of HTTP query parameters 
to be used as the cache key, while still forwarding all the parameters to the origin through a feature called Query String Whitelisting.

Previously, customers could configure Amazon CloudFront to use all the query strings parameters as part of the cache key as well as forward them to the origin. This allowed customers to vary the content based on all these query parameters and allowed them to speed up dynamic, personalized content for their end users. With query string whitelisting, customers can now choose the query parameters that Amazon CloudFront should use for its cache key while still forwarding all query parameters to the origin. Customers now get further benefits for accelerating dynamic content due to higher cache-hit ratios and a reduced load on the origin by actively avoiding certain parameters (e.g., session ID) that are used by Amazon CloudFront to form the cache key


# Note(s)
* CloudFront distribution can be configured with S3 bucket from another AWS account as well.
* Single CloudFront distribution can have multiple origins.

