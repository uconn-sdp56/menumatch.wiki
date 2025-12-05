## 1. Overview
One of the core challenges in this MenuMatch project is the lack of training and testing data. Without this, it is very difficult for us to develop our own models, and also difficult for us to test or evaluate the accuracy of pretrained models. To solve this issue, we decided to start a data collection initiative where all four of our group members would bring weighing scales to the UConn dining halls to measure and capture photos of the meals and foods we each eat here on campus. To aid this initiative, we decided it would be a good idea to make a web application to help us keep track of all the samples we have collected, and analyze where we can do better or more. We call this app MenuMatch Labeler (MML).

## 2. System Architecture

At a high level, this application uses React (JavaScript) in the frontend hosted on GitHub pages, and utilizes a cloud native AWS serverless architecture in the backend, primarily using AWS Lambda, API Gateway, S3, and DynamoDB. The below sections will explain why and how we did that.

<p align="center">
  <img height="400" alt="image" src="https://github.com/user-attachments/assets/9fb1f065-1df2-4500-996c-2c959a30bb1e" />
</p>


### 2.1 - Design Goals and Constraints

The primary goal of this application is to make it easy for our 4 teammates to consistently capture and use labeled meal data. Because of this, we want to be able to store images and their metadata in a way that is easy to use in later research and analysis.

We also wanted to keep the infrastructure cheap and almost free to use, so we decided to go with a serverless, pay as you go architecture with AWS. To prevent abuse of our application and its data, we also designed our application in way so that it can only be accessed by our own team members with a shared API token.

### 2.2 - AWS Simple Storage Service (AWS S3)

We use AWS S3 for storing the actual images associated with each sample. Essentially, we have what is called an S3 bucket, in which the images are stored as key and object pairs. Each image maps to a unique key, and anyone with the correct authorization can upload to this bucket and also download from it.

### 2.3 - AWS DynamoDB - Sample Metadata/Labels Storage

For each uploaded sample, there are three pieces of metadata as well as the labels for that image. The metadata consists of three attributes that describe where the photo was taken (dining hall, meal time, date), and the labels represent what menu items are on the plate and how many servings of that item there is.

We use a **single DynamoDB table** with the following schema:

* **Partition key**

  * `objectKey` – S3 object key for the uploaded image

* **Attributes**

  * `mealtime` – Meal type (e.g., `breakfast`, `lunch`, `dinner`)
  * `mealDate` – Calendar date of the meal in `YYYY-MM-DD` format
  * `dining_hall_id` – Identifier for the dining hall where the photo was taken
  * `difficulty` – Difficulty level for the sample (used for labeling / model training)
  * `items` – List of menu items on the plate, each with:

    * `id` – Internal menu item identifier
    * `name` – Human-readable menu item name
    * `num_servings` – Number of servings of that item on the plate
  * `createdAt` – ISO 8601 timestamp when the item was created
  * `uploadedBy` – UConn NetID of the user who uploaded the sample

Here is an example of an item in this table:
```json
{
  "objectKey": "v1/b9c752fb87d9490e879e9413a353c42a.jpg",
  "mealtime": "lunch",
  "mealDate": "2025-03-15",
  "dining_hall_id": "5",
  "difficulty": "medium",
  "items": [
    { "id": "117463", "name": "Grilled Chicken Breast", "num_servings": 1 },
    { "id": "400145", "name": "Mixed Greens Salad", "num_servings": 2 }
  ],
  "createdAt": "2025-03-15T12:34:56Z",
  "uploadedBy": "jjk21004"
}
```

### 2.4 AWS Lambda

In order to manage our data and run the application's business logic, we need somewhere to deploy our code. For this application, we decided to go with an AWS serverless architecture. Serverless is great because it means we do not have to have our servers running 24/7, rather, the code instances only run when someone invokes one of them. This is perfect for our use case since this application will only be used sporadically by only a couple of users, and since serverless is pay as you go, this would result in an almost free deployment and operating cost, only a few cents per month.

Here are the 5 lambdas we created, each is linked to the actual code in our repository:
- [presign_upload](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/aws/lambdas/presign_upload/presign_upload.py) - Generates a presigned PUT URL so the frontend can upload an image directly to S3 without exposing AWS credentials
- [upload_metadata](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/aws/lambdas/upload_metadata/upload_metadata.py) - Validates the request and stores labeling metadata (mealtime, date, dining hall, items, etc.) in the DynamoDB metadata table. Enforces required fields and basic numeric validation for the input number of servings for each item labeled.
- [get_dataset](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/aws/lambdas/get_dataset/get_dataset.py) - Scans the DynamoDB metadata table and returns all recorded items, along with counts, converting DynamoDB types into JSON to be used by the frontend
- [get_dataset_item](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/aws/lambdas/get_dataset_item/get_dataset_item.py) - Looks up and returns a single record by its S3 `objectKey`. This is used for viewing or debugging one specific labeled sample.
- [presign_download](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/aws/lambdas/presign_download/presign_download.py) - Generates a presigned GET URL for the frontend so user can view and download an image from the S3 bucket using the stored objectKey. This keeps the bucket private, but allows authorized users to fetch the sample images.



### 2.5 - API Gateway

In order to manage connections to invoke our AWS Lambda functions, we will use an HTTP API Gateway resource. This allows us to route HTTP traffic to invoke the correct lambdas through an API. All functions are protected with the shared API token and return CORS-friendly responses for the frontend.

Endpoints:
- `POST /uploads/presign` - [presign_upload](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/aws/lambdas/presign_upload/presign_upload.py)
- `POST /uploads/metadata`- [upload_metadata](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/aws/lambdas/upload_metadata/upload_metadata.py)
- `GET /dataset` - [get_dataset](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/aws/lambdas/get_dataset/get_dataset.py)
- `GET /dataset/{objectKey+}` - [get_dataset_item](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/aws/lambdas/get_dataset_item/get_dataset_item.py)
- `POST /downloads/presign` - [presign_download](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/aws/lambdas/presign_download/presign_download.py)

### 2.6 - Terraform
Terraform is an open-source, Infrastructure as Code (IaC) tool that lets us define the AWS resources that our application needs to have provisioned. Terraform provides version-controlled configuration files, allow the MenuMatch repository to hold all provisioning logic. Instead of manually creating S3 buckets, Lambda functions, or API Gateway endpoints in the AWS Management Console, we declare everything in `.tf` files.

Then, when we call `terraform apply -var-file="dev.tfvars"`, Terraform then:
1. Plans the changes (showing what will be created, updated, and destroyed)
2. Applies them consistently
3. Keeps state so future updates are incremental and safe

Here are the Terraform files used in this repo:

- [infra/main.tf](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/infra/main.tf) - defines all AWS resources

- [infra/variables.tf](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/infra/variables.tf) - declares Terraform input variables

- [infra/outputs.tf](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/infra/outputs.tf) - exports useful values (API base URL, bucket name, table name)

- [infra/README.md](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/infra/README.md) - explains how to run Terraform, required variables, and deployment steps

- [infra/example.tfvars](https://github.com/uconn-sdp56/menumatch-labeler/blob/main/infra/example.tfvars) - example configuration values for an environment

## 3. Frontend Workflow

The most important part of this entire application is the benefit that it brings to our users (us). Not only does this app make managing and storing our dataset much simpler, it also makes data collection more controlled, consistent, and systematic. Ultimately, the development of this application is not worth the effort unless it saves our group a significant amount of time while trying to collect data.

To start, the frontend for this application was made using React and JavaScript in the frontend, utilizing `react-router-dom` for page navigation. In order to connect with the backend, the developer must define an `API_BASE_URL` environment variable, which should match the API Gateway URL output by Terraform.

This application is available on the web at https://uconn-sdp56.github.io/menumatch-labeler/

### 3.1 Authentication Token (API Key)

When users first load into the website, they are prompted to input an API key. Without this API key, the app is not functional. We did this to make sure that only we had access to upload and download things from the API, while still have the application deployed live.

<p align="center">
<img height="400" alt="image" src="https://github.com/user-attachments/assets/9605e05b-5e6c-4480-862f-b3fb372f7b48" />
</p>

### 3.2 Upload Page

On the Upload page, users can start by uploading a 1024x1024 image of a sample plate of food from a UConn dining hall. Before submitting to the backend, the user inputs core metadata such as the dining hall, meal time, and date, as well as side pieces of metadata, like the relative "difficulty" of the plate and who took the sample. After this, the user inputs the classification and estimation labels based on the amount of food that they measured with a scale at the dining hall. Once complete, the photo along with the metadata is sent to the backend for validation, and then users can see the sample on the Dataset page.

<p align="center">
<img height="400" alt="image" src="https://github.com/user-attachments/assets/8e87ad56-2410-480a-bc0f-1f48abcf2e67" />
</p>

### 3.3 Dataset Page

The Dataset page shows all of the samples that we have already collected in a table. A user can click on a row in the table to see more detailed information, like the image itself and the labels.

<p align="center">
<img height="400" alt="image" src="https://github.com/user-attachments/assets/5b60303b-5e58-4cc0-a57d-b3cf2fffcf44" />
</p>

### 3.4 Coverage Page

The Coverage page is a tool for our team to search up what menu items have already been collected and what items have not been collected. There are over 2100 unique menu items at UConn, so it will certainly take a while for us to get a significant piece of the database covered. One cool feature on this page is the menu context filter, where you can essentially just use it to see where you can get certain foods for the day, especially ones we haven't covered yet.

<p align="center">
<img  height="400" alt="image" src="https://github.com/user-attachments/assets/3d49b7a5-e826-4c23-a695-0123cf1870ab" />
</p>

