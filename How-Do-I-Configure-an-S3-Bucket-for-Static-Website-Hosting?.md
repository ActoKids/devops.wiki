To configure an S3 bucket for static website hosting
1.	Sign in to the AWS Management Console and open the Amazon S3 console at https://console.aws.amazon.com/s3/.
2.	In the Bucket name list, choose the name of the bucket that you want to enable static website hosting for.
3.	Choose Properties.
4.	Choose Static website hosting.
After you enable your bucket for static website hosting, web browsers can access all of your content through the Amazon S3 website endpoint for your bucket.
5.	Choose Use this bucket to host.
a.	For Index Document, type the name of the index document, which is typically named index.html. When you configure a bucket for website hosting, you must specify an index document. Amazon S3 returns this index document when requests are made to the root domain or any of the subfolders. 
6.	Choose Save.
7.	Add a bucket policy to the website bucket that grants everyone access to the objects in the bucket. When you configure a bucket as a website, you must make the objects that you want to serve publicly readable. To do so, you write a bucket policy that grants everyone s3:GetObject permission. 

The following example bucket policy grants everyone access to the objects in the example-bucket bucket.
	{
	    "Version": "2012-10-17",
	    "Statement": [
	        {
	            "Sid": "PublicReadGetObject",
	            "Effect": "Allow",
	            "Principal": "*",
	            "Action": [
	                "s3:GetObject"
	            ],
	            "Resource": [
	                "arn:aws:s3:::example-bucket/*"
	            ]
	        }
	    ]
}

