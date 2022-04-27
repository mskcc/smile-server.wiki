## 1. How to run the publisher tool
- Instructions on how to use the publisher tool can be found [here](https://github.com/mskcc/smile-message-publisher/blob/master/README.md)
- Java command that you would use to run with json file reading mode:
`java -jar <path-to-jar> -j <json-filename.json> -t <publishing-topic>`

## 2. Publishing to the sample update topic - `MDB_STREAM.validator.igo-sample-update`
- Expected schema can be found [here](https://github.com/mskcc/smile-server/wiki/Schema-v2.1)
- Published data should reflect exactly what the sample metadata should be in the database (i.e., provide all fields/properties including data that isn't going to be updated for a sample. SMILE will persist exactly what's provided in the message published which means that fields would also be dropped if they are not provided in the message)
- Published messages should contain all the necessary fields not just the ones that are being updated. This message should be a **complete sample json**.

## 3. Publishing to the request update topic -  `MDB_STREAM.validator.igo-request-update`
- Expected schema can be found [here](https://github.com/mskcc/smile-server/wiki/Schema-v2.1)
- Published data should reflect exactly what the request metadata should be in the database (i.e., provide all fields/properties including data that isn't going to be updated for a sample. SMILE will persist exactly what's provided in the message published which means that fields would also be dropped if they are not provided in the message)
- Published messages should contain all the necessary fields not just the ones that are being updated. This message should be a **complete request json**.