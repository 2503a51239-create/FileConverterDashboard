FILECONVERT DASHBOARD

Open index.html in Chrome or Edge to view the responsive dashboard.

IMPORTANT: This is a frontend demonstration, not yet connected to AWS. The sample rows reflect the test.txt and sample.txt records you created. The upload interaction adds a demo row only; it does not upload to S3.

Your AWS resources so far:
- S3 bucket: s3-lab6-1239, with uploads/ and converted/ folders
- Lambda: FileConverterFunction
- DynamoDB: FileConversionJobsNew (jobId partition key)

To make the dashboard live, create API Gateway endpoints:
1. POST /upload-url: a Lambda returns an S3 presigned PUT URL.
2. GET /jobs: a Lambda reads recent records from DynamoDB.
Then connect those endpoints in app.js. Configure S3 CORS for the dashboard's web origin. Never put AWS secret keys in browser JavaScript.

Presentation accuracy: S3 upload + Lambda trigger + DynamoDB job tracking is not automatically file-format conversion. Claim actual conversion only after the Lambda transforms file contents and the output is verified.
