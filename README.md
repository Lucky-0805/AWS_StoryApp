#  Magic Story Time App

A fully serverless, interactive kids' storytelling web application built on AWS. Teachers can write or upload text-based stories, which are automatically converted to lifelike audio using AI and made immediately available on a kid-friendly web portal.

## 🚀 Architecture & Tech Stack

This project uses a 100% serverless AWS backend:
* **Frontend:** HTML, CSS, JavaScript
* **API Layer:** Amazon API Gateway
* **Compute:** AWS Lambda (Python `boto3`)
* **Storage:** Amazon S3
* **Database:** Amazon DynamoDB
* **AI/Text-to-Speech:** Amazon Polly

### How It Works:
1. **Teacher Upload:** The teacher submits a story via the web UI. 
2. **API Lambda:** API Gateway routes the POST request to the API Lambda, which saves the raw text file to the `stories/` folder in an S3 bucket.
3. **Audio Generation:** The S3 upload triggers a second Lambda function. This function reads the text, sends it to AWS Polly to generate an MP3 audio file, saves the MP3 to the `audio/` folder in S3, and logs the story metadata (Title, S3 paths, Timestamp) into DynamoDB.
4. **Kid's Portal:** When a child visits the site, a GET request is sent through API Gateway. The API Lambda scans DynamoDB and returns the list of available stories, linking directly to the public MP3 files in S3.

## 🛠️ Project Setup Instructions

### 1. Amazon DynamoDB
* Create a table named `StoryMetadata`.
* Set the Partition key to `StoryName` (String).

### 2. Amazon S3
* Create a bucket (e.g., `kids-story-app1122`).
* Inside the bucket, create two folders: `stories/` and `audio/`.
* Turn off **Block Public Access** for the bucket.
* Attach a Bucket Policy allowing public `s3:GetObject` access *only* for the `audio/*` directory.

### 3. AWS Lambda Functions
* **StoryProcessorLambda:** Triggered by `ObjectCreated` events in S3 (restricted to the `stories/` prefix). Requires an IAM role with S3 read/write, Polly synthesize, and DynamoDB write permissions.
* **StoryAppAPI:** Triggered by API Gateway. Requires an IAM role with S3 write (to upload text) and DynamoDB read (to fetch stories) permissions. 

### 4. Amazon API Gateway
* Create an HTTP API with two routes:
  * `GET /stories` -> Routes to `StoryAppAPI`
  * `POST /upload` -> Routes to `StoryAppAPI`
* Enable CORS for `*` origins and all methods.

### 5. Frontend
* Open `index.html`.
* Update the `API_URL` variable with your API Gateway Invoke URL.
* Update the S3 bucket URL in the `fetchStories` function to match your bucket name.
* Open `index.html` in a browser to use the app!