# Mission 7 — How computers communicate

## 1. Task / objective
Learn the basic network types and terms, check DNS and connectivity, and explain what happens when we open a website.

## 2. Work completed
### Basic network types
LAN, MAN, WAN

### Task 7.1 — Network concepts
|Concept|Explain it in your own words|Example|
|--|--|--|
|LAN|A network covering a small area, such as a home, lab or office|Students using same wifi in one building|
|MAN|A netwwork connecting a city or large campus area|Telecom|
|WAN|A network covering large geographical areas|Multinational firms|
|DNS|Translates a domain name into an IP address|Public and Private DNS services|
|Router|Connects networks and forwards data between them|WIFI router|
|Protocol|A set of rules devices to follow to communicate|HTTP, HTTPS, SMTP|
|Packet Switching|Data is divided into packets that travel across a network|Sending a text message, the message is broken down into several data packets and sent|
|Client-Server|A client requests a service and a server provides it|Requesting a github server|

### Task 7.2 — Observing network information
For connectivity test helps us to know whether the browser is loading or not and how many requests reponse is being given by the server

DNS lookup displays the DNS details and the IPv4 address

The role of DNS is to convert the domain name into it's IP address so that the data can be sent to the server of that particular IP address since domain name is not understood by router

### Task 7.3 — What happens when you open a website?
1) Opening a browser - Client starts the request
2) The requests are sent according to the protocol
2) DNS convers the domain name into IP address
3) Data packets are sent as requests to the IP address converted by DNS through the router
4) The server gets the data packets
5) Server gives a reponse based on the request made
6) The response arrives at our computer and the page loads up.

## 3. Commands / tools used
- `ping` - to check if the site is reachable and how many requests get a response
- `nslookup` - to see the DNS details and the IP address of a website

## 4. My understanding
I understood the different types of networks like LAN, MAN and WAN and how they differ by the area they cover. DNS changes the website name into an IP address because the router only understands IP addresses. When we open a website, the request goes as small data packets through the router to the server and the server sends back the response, which loads the page.

## 5. Difficulties faced
No major difficulties

## 6. How I resolved them
Not applicable

## 7. Evidence / files
- `README.md`

## 8. Commit details
Commit message - "Explain networking concepts and website communication"

Committed and pushed to GitHub on the master branch.
