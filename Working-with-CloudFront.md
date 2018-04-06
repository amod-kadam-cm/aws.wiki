# Lab - Setting up CloudFront

Follow the instructions provided at [https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.html](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.html)

# Lab - Serving Private Content

# Cookie Support

You can now customize or personalize the dynamic content that you deliver to your users. You can now tell CloudFront to forward some or all of the HTTP cookies that it receives as part of a request to your custom origin server. Once you have done this for a particular distribution, CloudFront will use the forwarded cookie values as part of the key that it uses to identify a unique object in its cache.

Let’s say that you use a cookie called USERID to identify a particular user to your application and that your application uses this cookie to customize the images that it delivers to the user. After you tell CloudFront to pass the USERID cookie to your origin server (possibly running on an EC2 instance), the origin server can inspect subsequent requests and customize its responses accordingly. For example, it could watermark all returned images with the user’s name (“Customized for Jeff”). These customized images would be cached by CloudFront. This will speed access and will reduce the load on the origin server.

# Query String Support

We are pleased to announce that you can now configure Amazon CloudFront to use only a specific set of HTTP query parameters 
to be used as the cache key, while still forwarding all the parameters to the origin through a feature called Query String Whitelisting.
Previously, customers could configure Amazon CloudFront to use all the query strings parameters as part of the cache key as well as forward them to the origin. This allowed customers to vary the content based on all these query parameters and allowed them to speed up dynamic, personalized content for their end users. With query string whitelisting, customers can now choose the query parameters that Amazon CloudFront should use for its cache key while still forwarding all query parameters to the origin. Customers now get further benefits for accelerating dynamic content due to higher cache-hit ratios and a reduced load on the origin by actively avoiding certain parameters (e.g., session ID) that are used by Amazon CloudFront to form the cache key


# Note(s)
* CloudFront distribution can be configured with S3 bucket from another AWS account as well.
* Single CloudFront distribution can have multiple origins.

