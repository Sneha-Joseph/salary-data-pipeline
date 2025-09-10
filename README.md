# salary-data-pipeline
## 📖 Project Overview
This project implements a serverless data pipeline using AWS services to process employee salary data in real-time. It listens to a designated S3 bucket for incoming CSV files and aggregates salary information by country. The aggregated results are stored in another S3 bucket for further analysis or reporting.

---

## 📂 Architecture Diagram
![Architecture](path/to/your/image.png)

---

## ✅ Business Requirements
1. There is an S3 bucket where salary data files (in CSV format) are uploaded every hour.
2. A pipeline is triggered automatically whenever a new file is added to the bucket.
3. The pipeline reads the data, aggregates salary information by country, and processes it.
4. The aggregated data is stored in another S3 bucket for later use.
5. Logs for debugging are monitored using CloudWatch.

---

## 🛠 Tools & Technologies Used
- **AWS S3** – For storing incoming and aggregated data.
- **AWS Lambda** – To process and aggregate the data.
- **AWS IAM** – To manage permissions and security.
- **AWS CloudWatch** – For monitoring and debugging.

---

## 📥 How to Set Up
1. Create an S3 bucket for incoming CSV files.
2. Create another S3 bucket to store aggregated data.
3. Set up an IAM role with permissions for Lambda to access S3 and CloudWatch.
4. Write a Lambda function to process the data and upload aggregated results.
5. Set up an S3 event trigger to invoke Lambda when a new file is uploaded.
6. Test the pipeline by uploading sample CSV files.

---

## 📂 CSV File Format
The incoming CSV files should have the following columns:
- `employee_id`
- `name`
- `country`
- `salary`

Example:
```csv
1,John Doe,USA,70000
2,Jane Smith,Canada,80000
3,Alice Brown,USA,90000
