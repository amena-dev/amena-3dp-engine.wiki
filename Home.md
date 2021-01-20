Welcome to the amena-3dp-engine wiki!

Loop the following flow
- Dequeue from SQS.
- Download input images from S3 based on the queue information.
- Delete S3 input image.
- Generate a 3dphoto from the input image.
- Put the output image to the output bucket in S3.
    - If any error occurs, output error.json to the S3 output bucket.