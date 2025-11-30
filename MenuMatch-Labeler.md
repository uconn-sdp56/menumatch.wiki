## 1. Overview
One of the core challenges in this MenuMatch project is the lack of training and testing data. Without this, it is very difficult for us to develop our own models, and also difficult for us to test or evaluate the accuracy of pretrained models. To solve this issue, we decided to start a data collection initiative where all four of our group members would bring weighing scales to the UConn dining halls to measure and capture photos of the meals and foods we each eat here on campus. To aid this initiative, we decided it would be a good idea to make a web application to help us keep track of all the samples we have collected, and analyze where we can do better or more. We call this app MenuMatch Labeler (MML).

## 2. System Architecture

At a high level, this application uses React and Typescript in the frontend hosted on GitHub pages, and utilizes a cloud native AWS serverless architecture in the backend, primarily using AWS Lambda, API Gateway, S3, and DynamoDB. The below sections will explain why and how we did that.

### 2.1 - Design Goals and Constraints

The primary goal of this application is the make it easy for our 4 teammates to consistently capture and use labeled meal data. Because of this, we want to be able to store images and their metadata in a way that is easy to use in later research and analysis.

We also wanted to keep the infrastructure cheap and almost free to use, so we decided to go with a serverless, pay as you go architecture with AWS. To prevent abuse of our application and its data, we also designed our application in way so that it can only be accessed by our own team members with a shared API token.

### 2.2 - High Level Component Overview

### 2.3 Data Model and Key Identifiers

### 2.4

### 2.5 

## 3. Frontend Workflow

## 4. AWS Lambda Functions