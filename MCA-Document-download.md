
## MCA Document Process 

### Type of downloading document  - 
 - Event based - every month, MCA gives us the LEs list which are newly incorporated and stuck off means shutdown(deadpooled).
 - Usage based - Every 2 hr, we are checking how many unique LEs are visited on our platform.

### Flow of the process - 
- ***Fetcher***
   - The fetcher is basically for fetching the meta data of the documents of particular LE from MCA API.
   - The metaData is array of document object, where the filling date, file name and document code is important, example -
     ```json
       [
          {
            "name": "test-document",
            "dateOfFile": "12/04/2005",
             "documentCode": 5433333,
              ....
          }
       ]
       ```
   - Before sending to Download consumer, we are filterout the document code with exisitng document code in our db.
   - We create array of object, which will contains the above metaData and LEID, and CIN.
   - The MCA api is not allowed to download more than 5 documents, so we will send documents in batches, suppose, we have 100 document's object, so we will send 20 msgs which 5 unique document object.
- ***Download***
     - as we mentioned above, MCA is not allowed more than 5 document download, This consumer received the 5 document object with unique document code, It hits the MCA document download api in array of 5 document code.
     - From that MCA download API, we will gets the zip of 5 documents, we unzip them and store each document and save them into our S3 bucket.
     - After saving into S3 bucket, we are creating our SF object, which is basically our file object format.
------------------

### USAGE BASED 

- We are capturing the frontend logs, from where we can get the uniquely visited LEs logs.
- In this logs, the LE's Id will be present and now we have to send LE's id to Fetcher for fetching and downloading the documents.
- SF(statutoryfilings) is basically contains the `documentCode`, `tracxn url` and `dowload url`.

### EVENT BASED 

- In event based, every month 




**MCA/v2**
----------------
**MCA/v3**
_________________

