

## Create a new Project (if required)

1. Go to [[https://console.developers.google.com]].

2. On the dashboard, clicking on the project dropdown.

  ![2018-07-23_20-45-01](https://user-images.githubusercontent.com/848697/43079377-8b934806-8ebf-11e8-83cb-f36b22f580e9.png)

3. Select the required APIs. For example:

    * Google Drive API   
    * Google Slides API  
    *  Google Sheets API  
    *  YouTube Data API v3   

  See [here](https://developers.google.com/apis-explorer) for a list of services.

## Create Credentials (Service Account Key)

1. On the credentials tab, press **Create credentials** and select **Service account key**.

  ![2018-07-23_21-35-18](https://user-images.githubusercontent.com/848697/43079809-aed8823a-8ec0-11e8-9f12-b992edc351a6.png)

1. In the displayed page, enter an appropriate account name, for role choose **Project->Owner**, and choose **JSON** as the key type.

  ![2018-07-23_21-36-28](https://user-images.githubusercontent.com/848697/43079803-ab2fe8b2-8ec0-11e8-9239-6305d2bd548c.png)

1. Press the **Create** button, and a JSON file will be downloaded to your machine.

    DO NOT LOSE THIS FILE, AND KEEP IT PRIVATE.

## Get the Service Account email address

1. Back on the Credentials page, select **Manage service accounts** on the right.

  ![2018-07-23_21-24-15](https://user-images.githubusercontent.com/848697/43079421-ac804410-8ebf-11e8-8e10-55d071b396c1.png)

1. Take note of the email address of the Service Account.


By sharing documents with this email address they now become accessible to the Google API calls in your server.

The credentials downloaded in the JSON file can be placed in a directory where they are accessible to the server code.

# Warning

*UNDER NO CIRCUMSTANCES COMMIT THE JSON CREDENTIALS FILE TO GITHUB.*

*Anyone how has access to this file has access to your google APIs and files.*




