https://web.stanford.edu/class/msande91si/www-spr04/readings/week1/InternetWhitepaper.htm
http://taligarsiel.com/Projects/howbrowserswork1.htm
JSON / XML
https://cs.nyu.edu/courses/fall16/CSCI-UA.0480-007/
https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON
 
Response/Request
??? How does it ask for JS + CSS and express serves back html?
 
## Intro
 
## URL
* Universal Resource Locater
```
scheme/protocol - i.e http
domain/ip address
port - optional, 80 is http default port
path
query_string
fragment_id
 
protocol://domain:port/path?query_string#fragment_id
```
## HTTP
* Hyper Text Transfer Protocol (HTTP) is the application protocol for the web to retrieve documents, it is a basic response-request protocol.
* A client will try to connect to the address of a server, to establish a TCP connection and communicate on this connection.
 
### Request
* Structure of an HTTP Request Message consists of:
```
1) Request Line
2) Request Headers (https://en.wikipedia.org/wiki/List_of_HTTP_header_fields#Request_fields)[list of request header fields]
    a) Host: hostname of server being connected to.
3) Empty Line (\r\n) [https://www.w3.org/Protocols/rfc2616/rfc2616-sec2.html#sec2.2](carriage return/line feed)
4) Body
```
* Request Methods aka "verbs"[https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods](list of request methods) tell the server what action to perform:
```
GET - retrieve resource/data without other effects, data is passed through **Query Strings** of URL.
POST - requests that the server store data (create date), data is passed through body of request.
```
### Response
* Structure of an HTTP Request Message consists of:
```
1) Status Line
2) Response Headers (https://en.wikipedia.org/wiki/List_of_HTTP_header_fields#Response_fields)[list of response header fields]
    a) Content-Type: type of resource server is responding with
    b) Location: url to redirect if 300
3) Empty Line (\r\n) [https://www.w3.org/Protocols/rfc2616/rfc2616-sec2.html#sec2.2](carriage return/line feed)
4) Body (usually an HTML document)
```
### Status Codes
* 1XX : Informational, request received
* 2XX : Success, request received, understood, and acce
* 3XX : Redirection, additional action must occur to complete request
* 4XX : Client Error
* 5XX : Server Error
 
### netcat/curl/
 
## HTTP/2
 
 
## TCP/IP