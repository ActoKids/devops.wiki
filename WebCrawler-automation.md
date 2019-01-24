Currently, the WebCrawler code lives on an ec2 instance, that, when booted up, runs two scheduled tasks. 
1. To execute the WebCrawler.py file
2. Copy the .json output file to an s3 bucket

Improvements:
- Use a Linux based os for the ec2 instance that is cheaper and also comes default with Python/PIP installed.
- Automate the data entry into the agreed upon database.
