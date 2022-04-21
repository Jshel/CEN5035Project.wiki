# Component Types

## App Root
The App-Root component handles importing the Header,Body,and Footer. App-Root also handles the basic loading of the cookie information from the go backend. It sends an HTTP Get request for the current session if available. If available, the information is stored on in the GlobalComponent file effectively as a cookie and the page is redirected to the user page.

## Header
The header component serves as the Navbar at the top of the page. If the GlobalComponent contains session information, the Navbar replaces the Login button for a Logout. The logout button uses the HTTP endpoint at `/api/logout` in order to process the logout.

## Login Page

The Login Page component serves as the main portal to the users section of the website. There is a login button that sends an HTTP Post request at the endpoint `/api/login` to the backend and triggers either a success or fail notification depending on back-end response.

## Create Account

![signin](https://user-images.githubusercontent.com/32618925/164353119-3d30f01d-baeb-4b67-9d22-3bcb9f254cc8.gif)

This page allows for the creation of a new account on the back-end. The create account form sends a HTTP Post request at the endpoint `/api/create-account` to the backend with the user data. If not other user is found then the account is created and the user is directed to the login page. If the user already exists, then  a notification triggers similar to the login page.

## Users (Lazy Loading)

The users page is lazy loaded on the website. This ensured that the user page had its own module and was able to create custom routes on the fly when new users were created. The users page also receives lazy loaded data from the backend, such as number of contracts, list of contracts, user name, etc. This information is used to dynamically populate the website. 

## Analytics Card

The Analytics Card components are the individual counts from each of messages and contracts for the current attorney. That information is then displayed to the user through the analytics card. This component uses the `/api/count-messages` endpoint to populate the card.

## Field List

This Field List component contains all the structuring for the list of contracts and messages. These components are dynamically populated and utilizes the `/api/get-message` with the `get n` parameter. The response is parsed and populated into rows of the field list element. This is used for searching for contracts and messages.

![searchContract](https://user-images.githubusercontent.com/32618925/164354587-9e7ef218-8c8c-4b66-9de0-f4131e7168a3.gif)

![searchmessage](https://user-images.githubusercontent.com/32618925/164354547-c2fbcf5d-0f8f-472f-8ede-3048f13ecc25.gif)

## Uploading Contracts and Messages

By clicking "Send Contracts", the user can visit a form to fill in data for a given contract. They can then click "Send" to add the contract to the backend database. The same can be done for messages.

![contractForm](https://user-images.githubusercontent.com/32618925/164354208-f44a94c5-3b4c-4947-8dfc-678834224ce8.gif)

![sendmessage](https://user-images.githubusercontent.com/32618925/164354618-78da4df0-1346-421f-9d42-6cec367f2196.gif)

## View Contract

After searching for and finding a contract, the user can click the "View" button next to the given contract to open up the PDF of that contract.

![viewContract](https://user-images.githubusercontent.com/32618925/164354798-f1767a87-c87b-4bd1-acfa-5dc3979a0b94.gif)

## View Message

After searching for and finding a message, the user can click the "View" button next to the given message to view its contents in a Bulma modal.

![viewMessage](https://user-images.githubusercontent.com/32618925/164354883-bee4b089-2114-4d63-afdb-1eac242d6ae5.gif)

