# **MOD WebSocket Server**

Author: Yannis Plaschko

(TINF20C, SWE I Praxisprojekt 2021/2022)

Project:Websockets in a lwIP HTTP Server

Customer:Rentschler &amp; Holder

Rotebühlplatz 41

70178 Stuttgart

Supplier:Team 4:Laura Reeken, inf20051@lehre.dhbw-stuttgart.de

Benjamin Esenwein, inf20074@lehre.dhbw-stuttgart.de

Yannis Plaschko, inf20093@lehre.dhbw-stuttgart.de

Maximilian Meier, inf20084@lehre.dhbw-stuttgart.de

Lucas Kaczynski, inf20147@lehre.dhbw-stuttgart.de

Isabel Schwalm, inf20085@lehre.dhbw-stuttgart.de

Rotebühlplatz 41

70178 Stuttgart

| **Version** | **Date** | **Author** | **Comment** |
| --- | --- | --- | --- |
| 0.1 | 29.04.2021 | Yannis Plaschko | created |
| 0.9 | 02.05.2021 | Yannis Plaschko | Filled in details |
| 1.0 | 04.05.2022 | Yannis Plaschko | Finalized document |

**CONTENTS**

**1.**** Scope 3**

**2.**** Abkürzungen 3**

**3.**** Module Requirements 3**

**3.1 Demo Website 3**

**3.2 Requirements 3**

**3.3 Module Context 3**

**4.**** Analysis 3**

**5.**** Design 3**

**6.**** Implementation 4**

**7.**** Module Tests 5**

**7.1 Module Testplan 5**

**7.2. Module Testreport 5**

**8.**** Summary 5**

1.
# **Scope**

This documentation discusses the Graphical User Interface of the lwIP Server to the test the functionality of the restful API.

1.
# **A**** bbreviations**

- GUI – Graphical User Interface
- API – application programming interface
- lwIP – Lightweight IP

1.
# **Module Requirements**

## 3.1 Demo Website

This module serves a website to the User, which can be used to communicate with the lwIP Server.

Following Features have been implemented:

- The user is able to issue a restful API request to &quot;\&lt;lwIP-adress\&gt;/identification&quot;, which the server correctly recognizes.
- A button exists on the demo website, that can forward the user to the &quot;\&lt;lwIP-adress\&gt; /identification&quot; endpoint.

## 3.2 Requirements

This module implements the following Project requirements: /NF10/, /F30/.

/NF10/: For this nonfunctional requirement to be met the additional code must be kept to a minimum. This requirement has been met. The design was kept minimal while also being clear, concise and demonstrating the possibility of having a much more stylized.

/F30/: Both requirements are based on the User Interface of the Testclient. The Testclient enables the user to interact with the restful API-Endpoints to receive data from the Server.

## 3.3 Module Context

This module provides a simple Graphical User Interface to explain how to get a JSON-Object containing Information about the server. It achieves this by a text field containing instructions and a button to execute the request.

1.
# **Analysis**

To test whether the Rest-API endpoint works and can return a correct JSON-Object a simple GUI must be created which both explains what a user should do as well as what is supposed to happen to pass the test. To achieve this the page needs little more than a text paragraph explaining what the user is supposed to do and the expected outcome and a simple way to start the test.

1.
# **Design**

![](RackMultipart20220504-1-xt8pd9_html_fb570edbc59f14d6.png)

1.
# **Implementation**

The User Interface gets implemented with the httpserver-netcon.c file. Through this a high compatibility with the remaining lwIP code is achieved and further Improvements to the lwIP code base can be easier developed. The HTML Code is served using a static char array.

staticconstchar http\_html\_hdr[] = &quot;HTTP/1.1 200 OK\r\nContent-type: text/html\r\n\r\n&quot;;

staticconstchar http\_index\_html[] = &quot;\&lt;html\&gt;\&lt;head\&gt;\&lt;title\&gt;Test\&lt;/title\&gt;\&lt;style\&gt;.clickme{background-color: #EEEEEE;padding: 8px 20px;text-decoration:none;font-weight:bold;border-radius:5px;cursor:pointer;}.danger{background-color:#FF0040;color: #FFFFFF;}.danger:hover{background-color:#EB003B;color: #FFFFFF;}\&lt;/style\&gt;\&lt;/head\&gt;\&lt;body style=\&quot;background-color: #dfdfe2;\&quot;\&gt;_\&lt;img src=\&quot;https://static.wikia.nocookie.net/lwip/images/b/bc/Wiki.png/\&quot;\&gt;_\&lt;h1 style=\&quot;font-family:&#39;Courier New&#39;\&quot;\&gt;lwIP Test Application\&lt;/h1\&gt;\&lt;p style=\&quot;background-color: #d0d0d5; font-family:&#39;Courier New&#39;; font-size: 20px;\&quot;\&gt;The following link goes to the /identification endpoint to test GET-Request functionality of said endpoint. The Enpoint should return a json object containint Information. Among other things it should contain the IP-Adress of the lwIP-host application\&lt;/p\&gt;\&lt;a href=\&quot;/identification\&quot; class=\&quot;clickme danger\&quot;\&gt;Get Test\&lt;/a\&gt;\&lt;/body\&gt;\&lt;/html\&gt;&quot;;

1.
# **Module Tests**

This Section contains Tests, whether the Requirements raised by this module function according to the specifications. Further Descriptions of the Tests can be found in the System test plan.

## 7.1 Module Testplan

| **Test-ID** | **Req. - ID** | **Functionality** |
| --- | --- | --- |
| 1 | LF10: Connect to the WebSocket | This test verifies that the Testclient is able to connect to the WebSocket. |
| 2 | LF20: Message the Server | This test case verifies that a message sent to the server will be echoed back by it. |
| 3 | LF30: Disconnect from WebSocket | This test case verifies that the Testclient can destroy an existing connection. |

## 7.2. Module Testreport

| **Test-ID** | **PASS / FAIL** | **When failed: Observation** | **Tester** |
| --- | --- | --- | --- |
| 1 | FAIL | Couldn&#39;t be tested – no implementation of WebSocket&#39;s / Testclient | Y. Plaschko |
| 2 | FAIL | Couldn&#39;t be tested – no implementation of WebSocket&#39;s / Testclient | Y. Plaschko |
| 3 | FAIL | Couldn&#39;t be tested – no implementation of WebSocket&#39;s / Testclient | Y. Plaschko |

1.
# **Summary**

This modules requirements couldn&#39;t be implemented due to time constraints, thus it was impossible to execute the Testplan. In Accordance with Mr. Rentschler the focus was shifted on different requirements and further work on the GUI was discontinued.

![Shape1](RackMultipart20220504-1-xt8pd9_html_a3eb0db50bc0efb5.gif)

2

 ![](RackMultipart20220504-1-xt8pd9_html_5980b13cdea34dae.gif)BC – Websockets lwIP | TINF20C | Team 4 | 04/05/2022