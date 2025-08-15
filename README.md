<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b3/Salt_transport_by_a_camel_train_on_Lake_Assale_%28Karum%29_in_Ethiopia.jpg/960px-Salt_transport_by_a_camel_train_on_Lake_Assale_%28Karum%29_in_Ethiopia.jpg" alt="CamelKaravan" width="2000"/>
</br>
<div align="center">
<h1><strong>Karavan Timezone Service 🍎</strong></h1>
<p>
</p>
</div>
<div align="center>"
</br>  
<strong>A simple microservice made with Apache Camel Karavan that provides the current time in New York.</strong></br>
 
(Why New York only? Well, i like NYC skateboarding and so it was the fastest idea i've had for this project.)
</br>
</br>
Created as starting point for learning the basics of Apache Camel Karavan and its visual designer.
</br>
</div>
</br>


<strong>📡 Features</strong>
----------------
</br>
<strong>Web Endpoint:</strong> Exposes an HTTP GET endpoint at /time.
</br>
<strong>Timezone Conversion:</strong> Fetches the current server time and correctly gives it back to you a live result.
</br>
<strong>Lightweight:</strong> Single integration file using Camel JBang, no complex project setup or complex coding activity is required.
</br>

<strong>🤔 How to Run</strong>
---------------
</br>
This project is designed to be run from the command line using Camel JBang.
</br>
<strong>jbang camel@apache/camel run karavantime.camel.yaml --dev</strong>
</br>
</br>

<strong>⚠️ Prerequisites</strong>
----------------
</br>
- JBang installed on your system. (if needed: -> https://camel.apache.org/manual/camel-jbang.html)
</br>
- Java Development Kit (JDK).
</br>
</br>

<strong>💻 Tools & Technologies</strong>
-----------------------
</br>
<p align="center">
<a href="#"><img src="https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=F0F0F0" alt="macOS"></a>
<a href="#"><img src="https://img.shields.io/badge/Spotify-1ED760?logo=spotify&logoColor=white" alt="Spotify"></a>  
<a href="#"><img src="https://img.shields.io/badge/Apache-D22128?logo=apache&logoColor=fff" alt="apache"></a>
<a href="#"><img src="https://custom-icon-badges.demolab.com/badge/Visual%20Studio%20Code-0078d7.svg?logo=vsc&logoColor=white" alt="VSC"></a>  
<a href="#"><img src="https://img.shields.io/badge/Opera-FF1B2D?logo=Opera&logoColor=white" alt="Opera"></a>
<a href="#"><img src="https://img.shields.io/badge/Google-4285F4?logo=google&logoColor=white" alt="Google"></a>  
<a href="#"><img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=fff" alt="Git"></a> 
<a href="#"><img src="https://img.shields.io/badge/GitHub-%23121011.svg?logo=github&logoColor=white" alt="GitHub"></a> 
</p>
</br>

<strong>🛠️ Tech Stack</strong>
-----------------------------
</br>
<strong>Apache Camel:</strong> Framework used to define the route's logic.
</br>
<strong>Camel JBang:</strong> Command-line tool that allows easy execution of Camel integrations.
</br>
<strong>YAML:</strong> The language used to define the integration route.
</br>
</br>


<strong>▶️ Running the Application</strong>
---------------------------------
</br>
1) Clone this repository.
</br>
</br>
2) Navigate to the project's root directory in your terminal.
</br>
</br>
3) Run the following command: <strong>jbang camel@apache/camel run karavantime.camel.yaml --dev</strong>
</br>
</br>
4) Once started you will see a line saying Vert.x HttpServer started on 0.0.0.0:8080, you can then test the endpoint.
</br>
</br>

<strong>🧑‍💻 Testing the Endpoint</strong>
----------------------------
</br>
Open your web browser and navigate to:
</br>
</br>
<strong>http://localhost:8080/time</strong>
</br>
</br>
You should see a plain text response with the current time in New York, for example:
</br>
</br>
<strong>Che ore sono a New York, right now? Sono le: 15-08-2025 12:20:41 EDT</strong>
</br>
</br>
