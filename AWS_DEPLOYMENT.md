# Week 8 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `calculator-api-1.0.0.jar` to **AWS Elastic Beanstalk (Corretto 21 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Sandesh Basnet
- **Student ID:** 77576075
- **AWS Region:** Asia Pacific (Sydney), ap-southeast-2
- **Elastic Beanstalk URL:** <http://ccd-week8-java-calculator-env.eba-vfkfyddp.ap-southeast-2.elasticbeanstalk.com>
- **POST `/api/calculate` Tested:** Yes. Power with a = 2 and b = 5 returned HTTP 201 and result 32.
- **Cleanup Confirmed (EB Environment Terminated):** Yes. The environment reached Terminated. The application, uploaded JAR, and temporary IAM role and profile were removed.

## Reflection & Observations
1. GET performs a calculation without adding it to history. POST creates a history entry as part of the calculation.
2. RestApiClient submitted power with inputs 2 and 5. POST returned HTTP 201 with result 32, and GET history returned HTTP 200 with the same entry. DELETE cleared history.
3. HTTP 200 indicates a successful read, 201 indicates a new history entry was created, and 400 indicates an invalid calculation such as division by zero.
4. Maven packaged an executable JAR using Corretto 21. The AWS CLI deployed it to a single t3.micro instance on Amazon Linux 2023. Elastic Beanstalk reported Ready and Green.
5. I checked the terminated environment status, confirmed the Week 8 application and S3 upload were absent, and removed the temporary IAM resources.
