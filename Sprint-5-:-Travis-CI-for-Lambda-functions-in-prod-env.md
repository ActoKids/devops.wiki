### Tasks 
- Create Travis CI for prod environment.
- Create different stages for all lambda functions.

### Travis file
**Link :** https://github.com/ActoKids/api/blob/dev/.travis.yml
 
### Tests
**Link :* https://travis-ci.org/ActoKids/api/builds/508658057?utm_source=github_status&utm_medium=notification

Running Travis CI
<img width="1439" alt="Screen Shot 2019-03-20 at 9 29 37 AM" src="https://user-images.githubusercontent.com/34498187/54702423-0c478480-4af4-11e9-8b69-9fd21416b27e.png">

Passed all deployment in dev env 
<img width="1440" alt="Screen Shot 2019-03-20 at 9 35 27 AM" src="https://user-images.githubusercontent.com/34498187/54702424-0e114800-4af4-11e9-9b8b-af1d9842f990.png">

AWS Lambda functions successfully deployed via Travis pipeline
<img width="1158" alt="Screen Shot 2019-03-20 at 2 31 13 PM" src="https://user-images.githubusercontent.com/34498187/54725562-c824a600-4b2c-11e9-91f5-f0301986c02f.png">

**Bug I got**
https://github.com/ActoKids/devops/issues/61
Travis is very strict about indentations. I was not having indentation between white on: and branch:. 