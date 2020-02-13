# **Welcome to the RandomError wiki!**

## **Summary:**

The aim of this project is to develop a **Weather Prediction** application based on API gateway architecture.
The functionalities of this application are build using microservices in a distributed environment.

**System Architecture**
***


![System Architecture](https://github.com/airavata-courses/RandomError/blob/assn1/plots/ArchitechtureDiagram.png)

Our System consists of four microservices - User Management, Session Management, Data Retrieval, and Data Modelling.

The user first register's onto the system. The user-entered data is transferred to the User Management microservice where the data is stored into the MongoDB.
On entering the data on the login page, the user's detail i.e. the username and password are sent to User Management service to authenticate the user.

User can either navigate to the "Search Radar Data" or "Get History" page
On navigating to the "Search Radar Data" page, the user entered parameters are sent to the Data Retrieval service through a message broker. The Data Retrieval service fetches the data through NEXRAD and sends the data to the Data Modelling Service as well as Session Management Service. The Session Management Service saves the data on to the database. The Data Modelling service fetches the data and plots as well as stores the plotted image on the user's local machine and sends the plotting timestamp to the Session Management Service which saves the data into the database.

On navigating to the "Get History" page, the user can enter the start and the end timestamps to get the history. The user entered parameters and send them to the session management service through the message broker. The Session Management service retrieves the data from the Database and sends the retrieved data back to the API through a message broker. The data received from the API is then displayed on to the UI.

## **Example Radar Ids you can search:**
KABR, KABX, KAKQ, KAMA, KAMX, KAPX, KARX, KATX, KBBX ,KBGM, KBHX, KBIS, KBLX, KBMX, KBOX, KBRO
For more radars visit https://s3.amazonaws.com/noaa-nexrad-level2/index.html
## **Languages used:**

1.Java 
* Install jdk from http://www.oracle.com/technetwork/java/javase/overview/index.html.

2.Python 
* Download python.org and download the latest version<br>
* To check if python is installed -> Type "python" in command prompt/terminal<br>

3.NodeJs
* Install the Node.js Installer from  https://nodejs.org/en/download/. Download the latest version.
* Install Node.js 
* Verify installation -> Open the command prompt/terminal and type the following<br>
      node -v or npm -v <br>
      It should display the installed version.<br>
## **Result**
The final result will be saved in plots folder which is in the root directory of the repository.

## **Team Members:**

1. Ashlesha Shinde 
2. Sairaj Gaonkar 
3. Bhakti Narvekar

