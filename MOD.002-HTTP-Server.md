# **MOD.002 HTTP-Server**

| **Version** | **Date** | **Author** | **Comment** |
| --- | --- | --- | --- |
| 0.1 | 29.04.2021 | Maximilian Meier | created |
| 0.9 | 02.05.2021 | Maximilian Meier | Filled in details |
| 1.0 | 04.05.2022 | Maximilian Meier | Finalized document |

# Table of contents
 - [1. Scope](#scope)
 - [2. Abbreviations](#ab)
 - [3. Module Requirements](#mr)
    - [3.1 Demo Website](#dw)
    - [3.2 Requirements](#r)
    - [3.3 Module Context](#mc)
  - [4. Analysis](#analysis)
  - [5. Design](#d)
  - [6. Implementation](#implementation)
  - [7. Module Tests](#mt)
    - [7.1 Module Testplan](#mt1)
    - [7.2 Module Testreport](#mt2)
  - [8. Summary](#su)

# 1. Scope<a name="scope"></a>

This documentation discusses the Graphical User Interface of the lwIP Server to the test the functionality of the restful API.

# 2. Abbreviations<a name="ab"></a>

- GUI – Graphical User Interface
- API – application programming interface
- lwIP – Lightweight IP

# 3. Module Requirements<a name="mr"></a>

## 3.1 Demo Website<a name="dw"></a>

This module serves a website to the User, which can be used to communicate with the lwIP Server.

Following features have been implemented:

- The user can issue a restful API request to &quot;\&lt;lwIP-adress\&gt;/identification&quot;, to which the server correctly responds in the JSON format.
- A button exists on the demo website, that can forward the user to the &quot;\&lt;lwIP-adress\&gt; /identification&quot; endpoint.

## 3.2 Requirements<a name="r"></a>

This module implements the following Project requirements: /NF10/, /F30/, /BUG40/, /BUG50/.

/NF10/, /BUG50/: For this nonfunctional requirement to be met the additional code must be kept to a minimum. This requirement has been met.

/F30/, /BUG40/: This functional requirement is about the test client. The backend of which has been implemented by this Module. An API Endpoint which when called returns a JSON-Object with information including the IP-Address of the Server which provides the endpoint.

## 3.3 Module Context<a name="mc"></a>

This module provides the backend to send a basic website containing explanations and to send a JSON response containing information about the server. It achieves this by implementing two different routes to the API. The first route is the base route. It responsds to a get request made to the &quot;\&lt;lwIP-adress\&gt;&quot; of the server and responds with a simple HTML page. The second route responds to requests made to &quot;\&lt;lwIP-adress\&gt;/identification&quot; with said JSON. Both responses can easily be adapted by changing the char array in which they are defined.

# 4. Analysis<a name="analysis"></a>

The HTTP-Server simply returns the JSON-Object when the correct endpoint is called. Since lwIP largely does not contain the necessary information needed to fill the object dynamically the servers IP-Address was added to demonstrate that this is possible.

# 5. Design<a name="d"></a>

![image](https://user-images.githubusercontent.com/47244435/166962578-c9541eaf-8d45-4950-9013-1dd4389f15d8.png)

# 6. Implementation<a name="implementation"></a>

The endpoints are implemented in the httpserver\_netconn.c file by reading out the buffer and determining the called endpoint from the GET-Request body. Note: an easy way to shorten the code used is by reducing the length of the endpoint to be called. While the IP-Address would be available in this context without getting it from the request itself the length is not provided and cannot be easily determined. Since a correctly formatted JSON-Object is the priority additional code had to be written to get the length of the IP-Address. In order to put the IP-Address into the JSON-Object it must be constructed from multiple char arrays. Depending on how the returned object is supposed to be structured, more or less individual arrays might have to be created and added together into the final object http\_index\_html2. For the corresponding header the content type was specified to application/json to specify that the returned objected is in the JSON format.
```c
if (buflen\&gt;=7 &amp;&amp;

buf[0]==&#39;G&#39; &amp;&amp;

buf[1]==&#39;E&#39; &amp;&amp;

buf[2]==&#39;T&#39; &amp;&amp;

buf[3]==&#39; &#39; &amp;&amp;

buf[4]==&#39;/&#39; &amp;&amp;

buf[5]==&#39;i&#39; &amp;&amp;

buf[6]==&#39;d&#39; &amp;&amp;

buf[7]==&#39;e&#39; &amp;&amp;

buf[8]==&#39;n&#39; &amp;&amp;

buf[9]==&#39;t&#39; &amp;&amp;

buf[10]==&#39;i&#39; &amp;&amp;

buf[11]==&#39;f&#39; &amp;&amp;

buf[12]==&#39;i&#39; &amp;&amp;

buf[13]==&#39;c&#39; &amp;&amp;

buf[14]==&#39;a&#39; &amp;&amp;

buf[15]==&#39;t&#39; &amp;&amp;

buf[16]==&#39;i&#39; &amp;&amp;

buf[17]==&#39;o&#39; &amp;&amp;

buf[18]==&#39;n&#39;) {

[…]

char startBlock[] = &quot;{ \&quot;DeviceClass\&quot;: \&quot;Windows PC\&quot;, \&quot;Manufacturer\&quot;: \&quot;lwIP - A Lightweight TCP/IP stack\&quot;&quot;;

char ipBlock[] = &quot;, \&quot;IP-Adress\&quot;: &quot;;

char secondBlock[] = &quot;,\&quot;Model\&quot;: null, \&quot;ProductCode\&quot;: null, \&quot;HardwareRevision\&quot; : 1, \&quot;SoftwareRevision\&quot; : \&quot;2.1.0\&quot;, \&quot;SerialNumber\&quot; : null, \&quot;ProductInstanceUri\&quot; : \&quot;https://savannah.nongnu.org/projects/lwip/\&quot;, \&quot;applicationSpecificTag\&quot; : null, \&quot;geolocation\&quot;: null, \&quot;sysUpTime\&quot; : null&quot;;

char endBlock[] = &quot; }&quot;;

[…]

netconn\_write(conn, http\_html\_hdr2, sizeof(http\_html\_hdr2) – 1, NETCONN\_NOCOPY);

netconn\_write(conn, http\_index\_html2, size - 1, NETCONN\_NOCOPY);

}
```
For a plain GET-Request to the default route the GUI page is returned as described in MOD Graphical User Interface (GUI).

# 7. Module Tests<a name="mt"></a>

This Section contains Tests, whether the Requirements raised by this module function according to the specifications. Further Descriptions of the Tests can be found in the System test plan.

## 7.1 Module Testplan<a name="mt1"></a>

| **Test-ID** | **Req. - ID** | **Functionality** |
| --- | --- | --- |
| 1 | LF40: Call API root | This test verifies that calling the Root Endpoint returns a sample website |
| 2 | LF50: Call API /something | This test case verifies that calling an undefined Endpoint results in an error Message |
| 3 | LF60: Call API /identification directly | This test case verifies that a direct call displays information about the Server. |
| 4 | LF70: Call API /identification from root | The test case verifies whether a click on the link redirects to displays information about the Server. |

## 7.2. Module Testreport<a name="mt2"></a>

| **Test-ID** | **PASS / FAIL** | **When failed: Observation** | **Tester** |
| --- | --- | --- | --- |
| 1 | PASS | - | Y. Plaschko |
| 2 | PASS | - | Y. Plaschko |
| 3 | PASS | - | Y. Plaschko |
| 4 | PASS | - | Y. Plaschko |

# 8. Summary<a name="su"></a>

This module was successfully implemented with all requirements. It is now possible to start LwIP with a basic API. The API provides a root route, which responds with a basic website, and the &quot;/identification&quot; route, which responds with Information about the Server in JSON format.