# Lab 6 — Processing Amazon S3 Events Using AWS Lambda

| Item | Details |
|---|---|
| Student | SOPHAL Mengchhiv |
| Student ID | e20221053 |
| Group | I5-GIC-C |
| Region | US East (N. Virginia) `us-east-1` |
| Bucket | `my-bucket-773615604325` |
| Lambda function | `educative-lambda-function` (Python 3.12, x86_64, role `LabRole`) |

## Objective

Use an S3 trigger to invoke a Lambda function each time a file is uploaded to a bucket. The function moves the file into a folder named after its file type (for example `png/`) and writes the number of files of each type to CloudWatch Logs.

## What I did

1. **Created the S3 bucket** `my-bucket-773615604325` in `us-east-1` with the default settings.
2. **Created the Lambda function** `educative-lambda-function` (Author from scratch, Python 3.12, x86_64), using the existing execution role `LabRole`. I replaced `lambda_function.py` with the lab code ([lambda_function.py](lambda_function.py)) and clicked **Deploy**.
3. **Added an S3 trigger** on the bucket with the event type **PUT** only (no prefix or suffix) and acknowledged the recursive-invocation warning.
4. **Tested the trigger** by uploading files one at a time (a `.png`, a `.md` and `SpatialFilters.pdf`). Each file was moved into its type folder, and new CloudWatch log events showed the updated counts.

## How the function works

- It reads the bucket name and object key from the S3 event.
- It finds the file type from the extension, using lowercase (`photo.PNG` gives `png`).
- S3 has no "move" operation, so the function copies the object to `<type>/<filename>` and then deletes the original.
- It lists the bucket, counts the objects under each top-level folder, and prints `We have N <type> file(s).` for each folder. Lambda sends `print` output to CloudWatch Logs.

## Why the trigger listens only to PUT

The function writes to the same bucket that triggers it. A browser upload is a **PUT** event, while the function's `copy_object` call is a **Copy** event. With only PUT selected, the function's own copy does not invoke it again. If **All object create events** were selected, each copy would start the function again. That second run would try to copy the object onto itself and fail, then Lambda would retry it. With code that wrote a new key each time, it would become an endless (and costly) loop.

## Results

### 1. Bucket organized by file type

![S3 bucket organized](images/01-s3-organized.png)

The uploaded file was moved from the bucket root into its type folder.

### 2. CloudWatch log output

![CloudWatch logs](images/02-cloudwatch-logs.png)

The log events show the `We have ... file(s).` lines with their timestamps. The counts change after each new upload.

## Problem I met

Two of my first uploads had file names with spaces or special characters. S3 sends the object key URL-encoded in the event (a space becomes `+`), so `copy_object` looked for a key that did not exist and failed with `NoSuchKey`. The file stayed at the bucket root, and the next run then failed with `KeyError: 'Contents'`, because the counting loop treated the loose file as a folder. Lambda also retried the failed runs automatically. I deleted the loose files, re-uploaded the pdf with a name without spaces (`SpatialFilters.pdf`). After that the function printed `We have 1 md file(s).`, `We have 1 pdf file(s).` and `We have 1 png file(s).`

## Clean up

- Deleted the Lambda function `educative-lambda-function`.
- Emptied and deleted the bucket `my-bucket-773615604325`.

## What I learned

- A trigger connects an event in one service (an S3 upload) to code in another (Lambda), with no servers to manage.
- The execution role (`LabRole`) decides what the function may do: here, read, write and delete S3 objects and write CloudWatch logs.
- When a function writes back to the bucket that triggers it, choose the event types carefully to avoid recursive invocations.
