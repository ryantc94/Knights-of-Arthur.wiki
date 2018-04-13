https://web.stanford.edu/class/msande91si/www-spr04/readings/week1/InternetWhitepaper.htm
http://taligarsiel.com/Projects/howbrowserswork1.htm
JSON / XML
https://cs.nyu.edu/courses/fall16/CSCI-UA.0480-007/
https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON
 
Response/Request
??? How does it ask for JS + CSS and express serves back html?
 
## Intro
* Every computer connected to the Internet has a unique address. This address is called an **IP (Internet Protocol) Address** which follows the pattern _nnn.nnn.nnn.nnn_ where n can be any number from 0 - 255.
* If you are connecting to the internet with an **ISP** you are usually assigned a temporary IP address. Connecting through **LAN** provides a permanent IP address or a temporary address from a **DHCP server**.

## Protocols and Stacks
* When sending a message from computer to computer the message has to be converted from text to electronic signals transmitted over Internet and then translated back. This is done through the **Protocol Stack**, which is usually built in to the computer's OS.
* Connections to the Internet are built on the **TCP/IP Protocol Stack** which looks like this:
```
Application Layer - protocol specific to applications
Transmission Control Protocol Layer - directs packets to specific application on an application using a port number
Internet Protocol Layer - directs packets to specific computer with correct IP address
Hardware Layer - converts binary packet data to electronic signals and back
```
![](http://www.theshulers.com/whitepapers/internet_whitepaper/images/ruswp_diag2.gif)
* Message is broken down into chunks by each layer, these chunks of data are called **Packets**. Data sent over the Internet is sent in manageable packets.
1. Packets start at Application layer and move to TCP layer and is assigned a port number.
2. Packets are then sent to IP layer where it receives its destination IP address.
3. Hardware layer will then turn packet into electronic signals and send it over phone line (??? and how does wifi work???).
4. ISP router has direct connection to phone line, looks at the packets IP address and figures out where to send packet.
5. When packet arrives at destination the process is reversed until it is in its original form.

## Networking Infrastructure
![](http://www.theshulers.com/whitepapers/internet_whitepaper/images/ruswp_diag3.gif)
* The ISP maintains a pool of modems for dial in customers that is managed by some form of computer which controls data flow to backbone/line router, this is called a **Port Server** setup.
* 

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