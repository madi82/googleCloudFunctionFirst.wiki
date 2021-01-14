To setup SDK in your machine and configure it to your google account please refer below video

> https://www.youtube.com/watch?v=k-8qFh8EfFA

## Deploying our functions
First, we have to set our project ID with the following 
command:
```
gcloud config set project [YOUR_PROJECT_ID]
```

Please check if your project has enabled Cloud Build API or not. To navigate 
```
Goto GCP console
Search for "API and Service" 
Select "Library"
Inside that search for "Cloud Build API"
Click on enable button
```
Goto specific folder
```
cd [FOLDER_NAME]
```

Then we deploy our function with this command:
```
gcloud functions deploy [FUNCTION_NAME] --runtime python37 --trigger-http
```

## Securely test deployed function
 
When we deploy it will ask function to deploy publicly to access all say NO. We will invoke function securely as we have limit of 2M per day requests

Once we deploy function and to invoke it, developer can use following command.

```
curl https://REGION-PROJECT_ID.cloudfunctions.net/FUNCTION_NAME -H "Authorization: bearer $(gcloud auth print-identity-token)"
```

or you can type below command and copy the bearer token then open **postman** and paste there in authentication tab by selecting type of auth as bearer

```
gcloud auth print-identity-token
```

More we need to get an idea 
```
https://cloud.google.com/functions/docs/securing/authenticating#firebase_authentication
```

## Deploying cloud functions with environment variables and other dependencies
We have to create a `.env.yaml` file and a `requirements.txt` file
in the same directory of our `main.py` and then run
the following command:
```
gcloud functions deploy [FUNCTION_NAME] --env-vars-file .env.yaml --runtime python37 --trigger-http
```
## Schedule Cloud Functions
We execute the following commands:
```
gcloud components install beta
gcloud components update
gcloud pubsub topics create [TOPIC_NAME]
gcloud pubsub subscriptions create cron-sub --topic [TOPIC_NAME]
```
## Deleting a Cloud Function
To delete a Cloud Function run the following command:
```
gcloud functions delete [FUNCTION_NAME]
```