We have attached a postman collection in this repository to showcase how to perform the calls to an AWS App Runner instance that is running this service.  

## Requirements
You can get postman from [their official website.](https://www.postman.com/)  

## Importing the collection
With postman, you can then import the `circuloos.postmanCollection.json` in this repository.  

You will either want to download the file by clicking the download button:  
![image](https://github.com/alastria/Circuloos/assets/17557714/494858c8-5633-45db-bf9b-4339934dd44f)

Or you can get a URL directly to the file on GitHub by clicking on the `raw` button when viewing the file:  
![image](https://github.com/alastria/Circuloos/assets/17557714/79a19011-9dc5-4ae3-981c-57f20468161b)

To import the file so, you will want to open postman, then on the top left click on `File` then click on `Import...`, or alternatively use the `Ctrl+O` default key bind to import:  
![image](https://github.com/alastria/Circuloos/assets/17557714/774ffb7c-cb21-4c13-8932-25b8f2f0d083)

You can then select the file you downloaded, or paste the URL of the raw file on GitHub (example URL: `https://raw.githubusercontent.com/alastria/Circuloos/main/circuloos.postmanCollection.json?token=GHSAT0AAAAAACSCHFJ2ITWIEZS2T4O5PXFWZSW65NA`):  
![image](https://github.com/alastria/Circuloos/assets/17557714/7e5e7240-8947-4a5b-acaf-861781fef4ac)

Postman will then automatically import the collection, and it will now be usable by you to test:  
![image](https://github.com/alastria/ERC721WithData/assets/17557714/ce93858a-f908-417a-b339-41fb59e22e75)

## Setting up the collection
Before you are able to execute any tests, you will have to get an API Key from us.  
If you already have an API Key, then in postman, within the collection itself, you should navigate to the variables tab:
![image](https://github.com/alastria/ERC721WithData/assets/17557714/9a6b2bfa-f861-4750-8857-f88799a3acef)

You will see 3 variables:
1. `host` - the server postman will send the requests to
2. `api-key` - The api key we gave you to authenticate to the instance we deployed in AWS App Runner
3. `erc721structDataAddress` - The address of a deployed AlastriaERC721StructData contract that we will interact with

You will want to paste your API Key directly into the current value of the api-key variable like so:
![image](https://github.com/alastria/ERC721WithData/assets/17557714/b1452b37-ca67-4599-a380-3c8aabb42a0b)

Dont forget to save the change you just made either with Ctrl+S or by pressing the Save button!
Once you have done this, the collection is set up, and you can start running the tests.

## Tests
There are a total of 5 requests prepared in this postman collection:
1. Deploying the contract
2. Minting a new token with ID 0 and some data
3. Retrieving the data for token ID 0
4. Updating the data for token ID 0
5. Burning the token with ID 0

Whilst all 5 requests are provided, there are only 2 tests for you to run.

### Test 1 - Minting a new token with ID 0 and some data

You will be running the `POST` request named `Mint token with ID 0`.  
This should give you a transaction response when running it.  

To run it, you will first have to open the request by clicking on it:  
![image](https://github.com/alastria/ERC721WithData/assets/17557714/42848200-eabe-4580-8363-3c7b4cf52284)

Once you have it open, navigate to the `Body` tab within the request.  
You will be able to see an example as to how you can create the token with a struct value:  
![image](https://github.com/alastria/ERC721WithData/assets/17557714/e668c1ed-0219-4074-a76d-867642cf32e2)

Feel free to change the value in between the double quotes (`"`) to something else.  
Once you are ready, you can run the request by pressing the `Send` button:  
![image](https://github.com/alastria/ERC721WithData/assets/17557714/f10d11b8-46de-45db-8d18-91f5e44a272f)

If all went well, you should be able to see a result on the bottom of your screen.  
This result provides you with the transaction receipt from the blockchain after executing the smart contract:
![image](https://github.com/alastria/ERC721WithData/assets/17557714/eb114d10-7f9c-4c5d-a7e7-a8d8e2177e09)

You can see in the image that there is a `Status: 200 OK` on the response.  
If you have it saying `Status: 403 Forbidden`, go back to [Setting up the collection](https://github.com/alastria/Circuloos/wiki/Testing-the-endpoints-with-Postman#setting-up-the-collection) and make sure the API key is correct, with no additional spaces or characters, and that you saved the collection.
Example of it saying `Status: 403 Forbidden`:  
![image](https://github.com/alastria/Circuloos/assets/17557714/e7c6d8f4-e1ab-4a8e-bb0b-653d7a01a33e)

### Test 2 - Burning the token with ID 0

You will be running the `POST` request named `Burn token with ID 0`.  
This should give you a transaction response when running it.  

To run it, you will first have to open the request by clicking on it:  
![image](https://github.com/alastria/ERC721WithData/assets/17557714/4c5ba032-33ce-482c-bc05-f8de7347f130)

Once you have it open, you can run the request by pressing the `Send` button:  
![image](https://github.com/alastria/ERC721WithData/assets/17557714/520c07e7-5285-43f7-9d2a-ff9d3f7bd9e5)

If all went well, you should be able to see a result on the bottom of your screen.  
This result provides you with the transaction receipt from the blockchain after executing the smart contract:
![image](https://github.com/alastria/ERC721WithData/assets/17557714/e96e6537-17f7-44fd-bdd3-40d75fce789a)

You can see in the image that there is a `Status: 200 OK` on the response.  
If you have it saying `Status: 403 Forbidden`, go back to [Setting up the collection](https://github.com/alastria/Circuloos/wiki/Testing-the-endpoints-with-Postman#setting-up-the-collection) and make sure the API key is correct, with no additional spaces or characters, and that you saved the collection.
Example of it saying `Status: 403 Forbidden`:  
![image](https://github.com/alastria/Circuloos/assets/17557714/e7c6d8f4-e1ab-4a8e-bb0b-653d7a01a33e)