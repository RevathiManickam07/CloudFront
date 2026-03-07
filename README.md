# Static Website Hosting Using Amazon S3 and CloudFront
# Amazon Cloudfront
**Amazon CloudFront** is a Content Delivery Network (CDN) service used to deliver content to users with low latency and high speed.
It stores cached copies of content at edge locations around the world.

**Why CloudFront is used**

1.Faster content delivery

2.Reduce load on origin server

3.Improve user experience globally

**Key Features**

**1.Global Edge Locations**

Content is cached in many global locations.

**2.Low Latency**

Users get content from the nearest location.

**3.Caching**

Frequently accessed files are cached.

# Amazon S3 (Simple Storage Service)

**Amazon S3** is a cloud object storage service used to store and retrieve any amount of data from anywhere on the internet.

You store data in buckets, and inside buckets the data is stored as objects (files).

**Examples of stored data:**

1.Images

2.Videos

3.Documents

4.Application backups

5.Static website files

# Why S3 is used

1.Highly durable (99.999999999%)

2.Unlimited storage

3.Easy to access via HTTP/HTTPS

4.Cost-effective storage

**Key Features of S3**

**Object Storage**

*Stores files as objects inside buckets.

**High Durability**

*Data is replicated across multiple AWS facilities.

**Versioning**

Keeps multiple versions of a file.

**Lifecycle Management**

Automatically move files to cheaper storage like Glacier.

**Static Website Hosting**

You can host HTML, CSS, JS websites.

**Security**

1.Bucket policies

2.IAM permissions

3.Encryption

**Real-Time Example**

Example: Photo storage app

A company builds a photo upload website.

**Flow:**

*User uploads photos.

*Photos are stored in S3 bucket.

Images are retrieved when users view their gallery.

**Example companies:**

*Netflix stores thumbnails in S3

*Instagram stores images in object storage systems like S3.

# Practical Steps involved in this project
**Step 1: Create S3 Bucket in Amazon S3**
![Image Alt](https://github.com/RevathiManickam07/CloudFront/blob/75fd627a8aa037d7365ce78ca9f003861e8f232c/S3%20%20BUCKET%20CREATION.PNG)

**Step 2: Create CloudFront Distribution in Console**
![Image Alt](https://github.com/RevathiManickam07/CloudFront/blob/871a337c63471a9f87206d12da8e71ec47f655a7/Cloudfront%20distribution.PNG)


**Step 3: Output of the application**
![Image Alt](https://github.com/RevathiManickam07/CloudFront/blob/32be26515082772f5be98156cd840d4d65f0fa20/CLOUD%20FRONT%20OUTPUT%20OF%20THE%20APPLICATION.PNG)


### Conclusion – Static Website Hosting Using Amazon S3 and CloudFront

The **Static Website Hosting using Amazon S3 and CloudFront** project demonstrates how a website can be hosted in a **highly scalable, secure, and cost-effective way using AWS services**. In this project, **Amazon S3** is used to store and host the static website files such as **HTML, CSS, JavaScript, and images**, while **Amazon CloudFront** acts as a **Content Delivery Network (CDN)** to deliver the website content to users with **low latency and high performance**.

By integrating S3 with CloudFront, the website content is distributed through **multiple edge locations across the world**, which improves loading speed and provides a better user experience. Additionally, CloudFront helps in enhancing **security, caching, and reliability** while reducing the load on the origin (S3 bucket).

Overall, this project shows how organizations can host static websites **without managing servers**, while benefiting from **high availability, scalability, faster content delivery, and reduced operational cost**. This architecture is widely used for **portfolio websites, landing pages, documentation sites, and small business websites**.



