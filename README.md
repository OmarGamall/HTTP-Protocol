# HTTP-Protocol
Here I am sharing my notes on HTTP protocol
### **What is HTTP?**

HTTP, which stands for **Hypertext Transfer Protocol**, is the foundational protocol for communication on the World Wide Web. It functions as a request-response protocol within the client-server computing model. In simple terms, it's the set of rules that browsers (clients) and servers use to talk to each other to exchange information, like when you want to load a webpage.

Development of HTTP was initiated by Tim Berners-Lee at CERN in 1989.

### **What is HTTP Used For?**

- **Client-Server Communication:** It defines how messages are formatted and transmitted, and how web servers and browsers should respond to various commands.
- **Fetching Web Resources:** When you enter a URL in your browser, it sends an HTTP request to the server to fetch resources like HTML files, images, videos, and scripts needed to display a webpage.
- **API Communication:** It's widely used for communication in Web APIs (Application Programming Interfaces), allowing different software applications to talk to each other.

### **Key Definitions**

HTTP functions on the [application layer](https://how.dev/answers/what-is-the-osi-model), allow the data to be sent/received on [TCP](https://how.dev/answers/what-is-tcp) connections established between the client ****and server.

HTTP is a **stateless**, **application-layer** protocol for transmitting hypermedia documents (like HTML).

- **Stateless:** The server does not remember anything about the client between requests. Each request is treated as entirely new. (State is managed using mechanisms like cookies and sessions, which are built *on top of*  HTTP).
- **Application-Layer:** It is one of the highest-level protocols in the TCP/IP suite, meaning it focuses on the content of the communication rather than how it gets from point A to point B (that's the job of lower-level protocols like TCP).

![image.png](attachment:528e1ec1-0851-4acc-a93b-7bb46f4cebf4:image.png)

### **The Client-Server Model**

All HTTP communication happens within a client-server architecture:

- **Client (User Agent):** (Any thing work on behalf the user) The party that initiates requests. This is almost always a web browser (Chrome, Firefox, Safari), but can also be a command-line tool like `curl`, or a mobile app , or a Email apps (e.g., Gmail, Outlook).
- **Server:** The party that serves documents or data in response to client requests. A server is typically a powerful computer running software
    
     Common server applications include: Web Servers (e.g., Apache, Nginx)  , Email Servers , Database servers
    

### Real-World Examples of the Client-Server Model

| **Use Case** | **Client** | **Server** | **Function** |
| --- | --- | --- | --- |
| **Email** | Gmail, Outlook | Gmail/Yahoo Mail Servers | Send/receive email messages |
| **Web Browsing** | Chrome, Firefox | Apache, Nginx | Access and display websites |
| **Cloud Storage** | PC, Mobile App | Google Drive, Dropbox Servers | Upload/download and sync files |

Building on our knowledge of HTTP, let's break down the concept of a URL. Think of HTTP as the *language* of communication, and the URL as the *address* you use to tell your browser who to talk to and what to ask for.

## **What is a URL?**

A **URL (Uniform Resource Locator)** is the address of a unique resource on the Web. It is a specific type of **URI (Uniform Resource Identifier)**. In simple terms, it's the full address you type into a browser's address bar to find a specific webpage, image, or file.

### **The Main Parts of a URL**

Let's dissect a complex example to see all possible parts:

`https://www.example.com:443/products/index.html?id=123&category=books#reviews`

This URL can be broken down into several main components:

### **1. The Scheme (or Protocol)**

- **Part:** `https://`
- **Purpose:** This tells the web browser (or other client) which **protocol** to use to access the resource. It defines the rules for the communication.
- **Common Schemes:**
    - `https://` - HyperText Transfer Protocol **Secure** (Encrypted). This is the modern standard.
    - `http://` - HyperText Transfer Protocol (Unencrypted). Legacy, not secure.
    - `ftp://` - File Transfer Protocol (for uploading/downloading files).
    - `mailto:` - Opens the default mail client to send an email.
    - `file://` - References a file located on your local computer.

### **2. The Authority (or Domain)**

This is a major section that itself contains several sub-parts: `www.example.com:443`

- **A. Subdomain**
    - **Part:** `www`
    - **Purpose:** A prefix to the domain name, acting as a subdivision. The `www` is a traditional subdomain for the web server, but it can be anything: `drive.google.com`, `news.ycombinator.com`, `maps.google.com`. It's often optional; `https://example.com` usually works the same as `https://www.example.com`.
- **B. Domain Name (Second-Level Domain SLD and TLD)**
    - **Part:** `example.com`
    - **Purpose:** The human-readable address of the website's server. It's translated into an IP address by the DNS (Domain Name System), which is like the phonebook of the internet.
    - `example` is the **Second-Level Domain (SLD):** which is the unique name chosen by the site owner.
    - `.com` is the **Top-Level Domain (TLD):** This indicates the type of entity or the geographic area the website is registered in. Examples include `.com` (commercial), `.org` (organization), `.gov` (government), and country codes like `.uk` (United Kingdom) or `.ca` (Canada).
- **C. Port (Optional)**
    - **Part:** `:443`
    - **Purpose:** Specifies the specific "gate" or "channel" on the server to connect to. Different ports are reserved for different services.
    - **Common Ports:**
        - `:443` - Default port for HTTPS.
        - `:80` - Default port for HTTP.
        - `:22` - Default port for SSH.
    - If no port is specified, the browser automatically uses the default port for the given scheme (443 for HTTPS, 80 for HTTP).
    - **Key Concept:** The combination of **IP Address + Protocol + Port** uniquely identifies a specific application on a specific server.
    
    ### Deep Look at Network Ports
    
    ### **What is a Network Port?**
    
    Imagine the **IP Address** (like `93.184.216.34` for `example.com`) as the street address of a large office building or a campus. This building houses many different services: a reception desk, a mailroom, a HR department, a security office, etc.
    
    A **Port** is the specific room number or extension number within that building. It's a virtual "door" that a specific service or application on a server is "listening" on.
    
    ### **In technical terms :**
    
    A port is a number between **0 and 65535** that serves as a communication endpoint in a computer's operating system. When a client sends a request to a server, it specifies both an IP address and a port number. The server's operating system listens for incoming requests on these ports and forwards them to the correct application.
    
    ### **How Ports Work in a URL**
    
    In a URL, the port is specified right after the domain name, separated by a colon `:`.
    
    **Syntax:**
    
    `<scheme>://<domain-name>:<port>/<path>`
    
    **Example:**
    
    `http://www.example.com:8080/myapp/index.html`
    
    This tells the browser: "Using HTTP, connect to the server at `www.example.com`, but instead of using the default door, go specifically to door number **8080**, and ask for the resource at `/myapp/index.html`."
    
    ### **Default Ports**
    
    Because it would be cumbersome to type the port for every single website, common services have **well-known default ports**. If you don't specify a port in the URL, the browser automatically uses the default port for the given scheme (the protocol).
    
    | **Scheme (Protocol)** | **Default Port** | **Purpose** |
    | --- | --- | --- |
    | **http** | **80** | Standard, unencrypted web traffic. You almost never see `http://example.com:80` because it's the default. |
    | **https** | **443** | Encrypted web traffic (TLS/SSL). This is the modern web standard. |
    | **ftp** | 21 | File Transfer Protocol control connection. |
    | **ssh** | 22 | Secure Shell, for secure remote administration. |
    | **smtp** | 25 | Simple Mail Transfer Protocol, for sending email. |
    
    **This is why these two URLs are identical in function:**
    
    1. `https://www.google.com/search`
    2. `https://www.google.com:443/search`
    
    The browser automatically uses port 443 for the `https` scheme.
    
    ## **When Would You See a Port Number in a URL?**
    
    You will explicitly see a port number in a URL when a web service is running on a **non-standard port**. This is very common in specific scenarios:
    
    1. **Development and Testing:**  When developers run a local web server on their own machine, they often use ports like `3000`, `8000`, or `8080` to avoid conflicts with other services. You'll frequently see URLs like `http://localhost:3000`.
    2. **Alternate Services:** A company might run a secondary web application or an admin panel on a non-standard port. For example, `https://www.example.com:8443` might lead to a special management interface.
    3. **Proxy Servers or Specific Applications:** Some applications, like the Plex media server or certain game servers, have web interfaces that run on custom ports.
    
    ### **The Three Main Port Ranges**
    
    Port numbers are divided into three categories:
    
    | **Range** | **Type** | **Description** | **Who Can Use It** |
    | --- | --- | --- | --- |
    | **0 - 1023** | **Well-Known Ports** | Reserved for standardized, common system services and protocols (HTTP, HTTPS, FTP, SMTP, etc.). | Requires administrator privileges on the server. |
    | **1024 - 49151** | **Registered Ports** | Can be registered by software companies for specific applications (e.g., MySQL uses 3306, MongoDB 27017). | Can be used by any user on the server. |
    | **49152 - 65535** | **Dynamic/Private Ports** | Not registered; used for temporary or private connections, often by the client side of a communication. |  |

### **3. The Path**

- **Part:** `/products/index.html`
- **Purpose:** This specifies the location of the specific resource on the server. It mimics the folder and file structure of the server's filesystem.
- `/products/` refers to a directory (folder).
- `index.html` is the specific file in that directory. Often, if a file isn't specified (e.g., just `/products/`), the server is configured to automatically serve a default file like `index.html` or `index.php`.
- Examples:
    - `/products/shoes/running-shoes.html` points to a specific HTML file.
    - `/api/users` points to the entire collection of "users" in an API.
    - `/api/users/123` points to a specific user with the ID `123` within that collection.
- **Function:** It's the **noun** of the operation. It answers the question: "What am I asking for?"

### **4. The Query String (or Parameters)**

- **Part:** `?id=123&category=books`
- **Purpose:** Used to send data to the server. This is crucial for dynamic websites, search pages, and forms. It provides **parameters** that modify or filter the request for that resource. It gives instructions on how to return the resource, but it doesn't change the fundamental identity of the resource itself.
- It begins with a question mark `?`.
- It consists of **key-value pairs** in the format `key=value`.
- Multiple parameters are separated by an ampersand char `&`.
- Examples:
    - In this example above, the server is being asked for a product with an `id` of `123` in the `category` of `books` (Filtering).
    - You've asked for a list of all books (the resource: `/books`). The query string `?genre=sci-fi&sort=price` filters that list to only show sci-fi books sorted by price.
    - You've asked for a specific product page (the resource: `/product/555`). The query string `?ref=newsletter&source=email` doesn't change the product page; it just tells the server you arrived from the newsletter, which it might use for analytics.

### **Summary: Resource vs. Parameter**

- The **Path** is core to the **identity** of what you are asking for. It's the **primary key**. Changing the path asks for a completely different thing.
- The **Query String** is ancillary. It provides **context** for the request. Changing the query string asks for the *same thing*, but perhaps in a different color, sorted a different way, or from a different source.

### **Practical Examples On Resource and Parameter**

Let's use a library API analogy.

| **URL** | **Explanation** |
| --- | --- |
| `GET /books` | **Path:** `/books`**Action:** "Get me the collection of all books." (The resource is the entire "books" collection). |
| `GET /books/1984` | **Path:** `/books/1984`**Action:** "Get me the specific book with ID '1984'." (The resource is that one specific book). |
| `GET /books?author=Orwell` | **Path:** `/books` (the collection)**Query String:** `?author=Orwell`**Action:** "Get me the collection of all books, but **filter it** to only show books by Orwell." |
| `GET /books?genre=dystopian&limit=10` | **Path:** `/books` (the collection)**Query String:** `?genre=dystopian&limit=10`**Action:** "Get me the collection of all books, but **filter it** to show only dystopian books and **limit the results** to 10." |
| `GET /books/1984/reviews` | **Path:** `/books/1984/reviews`**Action:** "Get me the collection of reviews for the specific book '1984'." (The resource is the "reviews" sub-collection *for that specific book*). |
| `GET /books/1984/reviews?sort=date&rating=5` | **Path:** `/books/1984/reviews` (the reviews collection)**Query String:** `?sort=date&rating=5`**Action:** "Get me the reviews for book '1984', but **sort them by date** and only show the ones with a **5-star rating**." |

### **5. The Fragment**

- **Part:** `#reviews`
- **Purpose:** This is a **client-side** bookmark. It points to a specific section or element *within* the loaded HTML page. The fragment is **never sent to the server**; the browser handles it entirely. It will automatically scroll the page to the HTML element with the corresponding ID (e.g., `<div id="reviews">`).

# **The HTTP Request/Response Cycle**

Imagine you are sitting at your computer and you type `https://www.example.com` into your browser's address bar and press Enter. Here’s what happens behind the scenes:

## **Phase 1: The Client Sends a Request**

### **Step 1: The Browser Parses the URL**

Your browser first breaks down the URL (`https://www.example.com` ) into its constituent parts:

- **Scheme:** `https` (This tells the browser to use the secure HTTP protocol ).
- **Host:** `www.example.com` (This is the server it needs to find).
- **Path:** (Implicitly `/`, the root path, since none was specified).

### **Step 2: DNS Lookup**

Computers communicate using IP addresses (e.g., `93.184.216.34`), not human-readable domain names. The browser needs to translate the host `www.example.com` into an IP address. This is the job of the **Domain Name System (DNS)**.

- The browser first checks its own cache, then the operating system's cache, to see if it already knows the IP address.
- If not, it sends a query to a DNS resolver server, which in turn may query other DNS servers until it finds the correct IP address for `www.example.com`.

### **Step 3: The Browser Establishes a TCP Connection**

Once the browser has the server's IP address, it needs to establish a reliable connection to it. It uses the **Transmission Control Protocol (TCP)** for this.

- The client (your browser) and the server perform a "three-way handshake" to establish a stable connection. This ensures both parties are ready to send and receive data.
- If the URL specified `https` (as in our example ), an additional "handshake" called **TLS/SSL** occurs on top of the TCP connection. This encrypts all the data that will be sent between the client and server, ensuring privacy and security.

### **Step 4: The Browser Constructs and Sends the HTTP Request**

Now that the connection is open, the browser constructs an HTTP request message. This plain-text message has a specific structure:

- **Request Line:** Specifies the HTTP method (`GET`), the path of the resource (`/`), and the HTTP version (`HTTP/1.1` or `HTTP/2`).
    - `GET / HTTP/1.1`
- **Request Headers:** Key-value pairs providing more information, such as the host, the browser type (`User-Agent`), the types of content it can accept (`Accept`), and any cookies for that domain.
    - `Host: www.example.com`
    - `User-Agent: Mozilla/5.0 ...`
    - `Accept-Language: en-US`
- **Request Body:** For a `GET` request, the body is empty. If this were a `POST` request (like submitting a form), the data being sent would be here.

The browser then sends this entire message to the server over the established TCP/TLS connection.

## **Phase 2: The Server Sends a Response**

### **Step 5: The Server Processes the Request**

The web server (e.g., Apache, Nginx, or IIS) at `www.example.com` receives the HTTP request.

- It parses the request line, headers, and body to understand what the client wants.
- It might pass the request to a server-side application (written in languages like Python, Java, PHP, or Node.js) to handle the logic. This could involve querying a database, checking a user's session, or running a calculation.
- In our simple case, the server identifies that the client wants the root HTML document (`/`).

### **Step 6: The Server Constructs and Sends the HTTP Response**

After processing, the server constructs an HTTP response message:

- **Status Line:** Includes the HTTP version, a status code, and a reason phrase. A successful request gets a `200 OK`.
    - `HTTP/1.1 200 OK`
- **Response Headers:** Key-value pairs providing information about the response, such as the type of content being sent (`Content-Type`), the size of the content (`Content-Length`), and caching instructions (`Cache-Control`).
    - `Content-Type: text/html; charset=UTF-8`
    - `Content-Length: 1256`
- **Response Body:** Contains the actual resource requested. In this case, it's the HTML code for the `example.com` homepage.

The server sends this response back to the browser through the same TCP/TLS connection.

## **Phase 3: The Client Renders the Page**

### **Step 7: The Browser Receives and Parses the Response**

The browser receives the HTTP response. It first reads the status code.

- If it's a `200 OK`, it knows the request was successful and proceeds to parse the response body.
- If it's a redirect (e.g., `301 Moved Permanently`), it will start a new HTTP request cycle for the new URL specified in the `Location` header.
- If it's an error (e.g., `404 Not Found` or `500 Internal Server Error`), it will display an error page.

### **Step 8: The Browser Renders the Webpage**

Assuming a `200 OK` response with HTML content:

- The browser's rendering engine starts parsing the HTML document to build the **Document Object Model (DOM)**, a tree-like structure representing the page's content.
- As it parses the HTML, it may encounter links to other resources, such as CSS stylesheets (`<link>`), JavaScript files (`<script>`), and images (`<img>`).
- For **each of these resources**, the browser initiates a **new HTTP request/response cycle** (repeating steps 1-7) to fetch them from the server.
- Once the CSS is fetched, it's parsed to create the **CSS Object Model (CSSOM)**. The DOM and CSSOM are combined to form the **Render Tree**.
- Finally, the browser uses the Render Tree to "paint" the pixels on the screen, and executes any JavaScript code.

The connection is then closed (or kept alive for future requests, a feature of HTTP/1.1 and later). The user now sees the fully loaded webpage.

# **HTTP Request Structure**

An HTTP request is a plain-text message sent by a client (like a web browser) to a server to ask for a resource or perform an action. Every request is made up of three main parts:

1. **The Request Line**
2. **The Headers**
3. **The Message Body** (optional)

Let's use a concrete example. Imagine you are submitting a login form on a website. Your browser might send a `POST` request that looks something like this:

```json
/*1.Request Line*/
POST /login HTTP/1.1
/*2.Request Header*/
Host: api.example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64 ) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/108.0.0.0 Safari/537.36
Content-Type: application/json
Content-Length: 54
Connection: keep-alive
/*3. Request Body (Optional)*/
{
  "username": "testuser",
  "password": "securepassword123"
}

```

## **1. The Request Line**

This is always the first line of the request and is the most critical part. It contains three pieces of information, separated by spaces.

`POST /login HTTP/1.1`

Request Line Three Components:

- **HTTP Method:** A verb indicating the desired action (e.g., `GET`, `POST`)
    
    This defines the action the client wants to perform.
    
    - `GET`: Retrieve a resource.
    - `POST`: Submit data to create a new resource (or for processing).
    - `PUT`: Update an existing resource.
    - `DELETE`: Remove a resource.
    - `HEAD`: Retrieve only the headers for a resource.
- **Path to Resource (or URI):** The location of the resource on the server (e.g.,  `/login` or `/images/logo.png` or `/api/users`).
    
    This specifies the path to the resource on the server that the request is targeting. It's the part of the URL that comes after the domain name. For example, in `https://api.example.com/login`, the path is `/login`.
    
- **HTTP Version:** The version of HTTP being used (e.g., `HTTP/1.1`)
    
    This indicates the version of the HTTP protocol being used. Common versions are `HTTP/1.1`, `HTTP/2`, and `HTTP/3`. This tells the server how to interpret the request and what features are supported.
    

---

## **2. The Headers**

Headers are a series of key-value pairs that provide additional context and **metadata** about the request. Each header is on a new line.

### **Common Headers:**

### **1. General Headers**

These apply to both request and response.

- **Cache-Control** → Defines caching rules.
    
    Example: `Cache-Control: no-cache`
    
    ---
    
- **Connection** → Controls connection persistence.
    
    This header controls whether the network connection should stay open after the current transaction finishes. `keep-alive` tells the server to keep the connection open for subsequent requests, which improves performance by avoiding the overhead of re-establishing the TCP connection.
    
    Example: `Connection: keep-alive`
    
    ---
    

### **2. Request-Specific Headers**

Provide context about the request.

- **Host** *(mandatory in HTTP/1.1)* → Specifies domain name of the server.
    
    This is the only **mandatory** header in HTTP/1.1. It specifies the domain name of the server the request is being sent to. This is crucial because a single server (with one IP address ) can host multiple websites. The `Host` header tells the server which website's content to serve.
    
    Example: **`Host: api.example.com`**
    
    ---
    
- **User-Agent** → Identifies client software.
    
    This is a string that identifies the client software making the request (e.g., browser type, version, and operating system). Servers can use this to send content optimized for a specific browser.
    
    Example: **`User-Agent: Mozilla/5.0`** 
    
    ---
    
- **Accept** → Tells server what content types client can handle.
    
    This header tells the server what kind of content formats (MIME types) the client is willing to accept in the response. `*/*` means the client will accept any format. A more specific example would be `Accept: text/html, application/json`.
    
    Example: **`Accept: application/json`**
    
    ---
    
- **Accept-Encoding** → Supported compression algorithms.
    
    Example: `Accept-Encoding: gzip, br`
    
    ---
    
- **Accept-Language** → Preferred languages for response.
    
    Example: `Accept-Language: en-US,en;q=0.9`
    

### **3. Entity Headers (Body-related)**

Describe the body of the request (mainly in POST/PUT/PATCH).

- **Content-Type** → Media type of body.
    
    This header describes the format of the data being sent in the message body. In this case, it's a JSON object
    
    Example: **`Content-Type: application/json`**
    
    ---
    
- **Content-Length** → Size of body in bytes.
    
    This specifies the size of the request body in bytes. The server uses this to know how much data to read from the incoming connection. This is also only needed if there is a request body.
    
    Example: **`Content-Length: 54`**
    
    ---
    
- **Content-Encoding** → If the body is compressed.

---

### **4. Authentication & Security Headers**

Used for login, authorization, or secure communication.

- **Authorization** → Credentials/token for authentication.
    
    Example: `Authorization: Bearer <token>`
    
- **Cookie** → Sends cookies to the server.
    
    Example: `Cookie: sessionId=abc123`
    
- **Origin** → Indicates the origin of the request (important for CORS).

---

## **3. The Message Body (Optional)**

The body (or payload) is the actual data being sent to the server. It is separated from the headers by a single blank line.

```json
{  
	 "username": "testuser",  
	 "password": "securepassword123"
}
```

- The body is used by methods like `POST`, `PUT`, and `PATCH` to send data.
- `GET` and `DELETE` requests typically do not have a body, as all the necessary information is usually contained in the URL and headers.
- The format of the body is specified by the `Content-Type` header. In this example, it's a JSON object containing the user's login credentials.

**Summary Table Of Request Parts:**

| **Part** | **Purpose** | **Example** | **Required?** |
| --- | --- | --- | --- |
| **Request Line** | Defines the action, target, and protocol version. | `POST /login HTTP/1.1` | **Yes** |
| **Headers** | Provide metadata about the request. | `Host: api.example.com` | **Yes** (`Host` is mandatory) |
| **Blank Line** | Separates headers from the body. | (empty line) | **Yes** |
| **Message Body** | Contains the data being sent to the server. | `{"username": "testuser", ...}` | **Optional** (depends on method) |

---

# HTTP Response Structure

An HTTP response is the message a server sends back to the client (e.g., a web browser) after receiving and processing a request. Its primary purpose is to deliver the requested resource (like an HTML page or image) or provide an error status.

The response has three main parts:

1. **Status Line**
2. **Headers**
3. **Body** (optional)

Let's deconstruct a typical HTTP response. Imagine your browser requested a webpage and the request was successful. The server's response might look like this:

```html
HTTP/1.1 200 OK
Date: Tue, 16 Sep 2025 14:30:00 GMT
Server: Apache/2.4.1 (Unix )
Content-Type: text/html; charset=UTF-8
Content-Length: 1256
Connection: close

<!DOCTYPE html>
<html>
<head>
  <title>Example Page</title>
</head>
<body>
  <h1>Hello, World!</h1>
  <p>This is a simple HTML page.</p>
</body>
</html>

```

### **1. The Status Line**

This is always the first line of the response and provides a quick summary of the outcome. It contains three distinct pieces of information.

`HTTP/1.1 200 OK`

- **HTTP Version: `HTTP/1.1`**
This indicates the version of the HTTP protocol the server is using for the response.
- **Status Code: `200`**
This is a three-digit number that signals the result of the request. Status codes are grouped into five classes based on their first digit:
    - **1xx (Informational):** The request was received and the process is continuing
        - **100 Continue** → Server received initial request, client should continue.
        - **101 Switching Protocols** → Server is switching protocols (e.g., HTTP to WebSocket).
        - **102 Processing** → (WebDAV) Request is being processed, no response yet.
        - **103 Early Hints** → Allows client to preload resources before the full response.
    - **2xx (Successful):** The action was successfully received, understood, and accepted.
        - **200 OK** → Request succeeded.
        - **201 Created** → Resource created successfully (e.g., after POST).
        - **202 Accepted** → Request accepted for processing but not completed yet.
        - **203 Non-Authoritative Information** → Response modified by a proxy.
        - **204 No Content** → Request succeeded, no response body.
        - **205 Reset Content** → Tells client to reset the document view.
        - **206 Partial Content** → Only part of the resource is returned (used with range requests).
        - **207 Multi-Status** → (WebDAV) Multiple responses.
        - **208 Already Reported** → (WebDAV) Duplicate information avoided.
        - **226 IM Used** → Server fulfilled request using instance manipulations.
    - **3xx (Redirection):** Further action is needed to complete the request.
        - **300 Multiple Choices** → Several options for the resource.
        - **301 Moved Permanently** → Resource permanently moved to a new URL.
        - **302 Found** → Temporarily moved (old: “Moved Temporarily”).
        - **303 See Other** → Redirect to another resource (usually after POST).
        - **304 Not Modified** → Resource not changed; use cached version.
        - **305 Use Proxy** → Resource must be accessed via proxy (deprecated).
        - **306 (Unused)** → Reserved, not used anymore.
        - **307 Temporary Redirect** → Temporary redirect, method unchanged.
        - **308 Permanent Redirect** → Permanent redirect, method unchanged.
    - **4xx (Client Error):** The request contains a syntax error or cannot be fulfilled.
        - **400 Bad Request** → Invalid request syntax.
        - **401 Unauthorized** → Authentication required.
        - **402 Payment Required** → Reserved for future use (rarely used).
        - **403 Forbidden** → Client has no permission.
        - **404 Not Found** → Resource not found.
        - **405 Method Not Allowed** → Request method not supported.
        - **406 Not Acceptable** → Server can’t produce acceptable response (per `Accept` headers).
        - **407 Proxy Authentication Required** → Authentication needed with a proxy.
        - **408 Request Timeout** → Client took too long.
        - **409 Conflict** → Conflict in request (e.g., resource state).
        - **410 Gone** → Resource permanently deleted.
        - **411 Length Required** → Missing `Content-Length`.
        - **412 Precondition Failed** → Request conditions not met.
        - **413 Payload Too Large** → Request body too big.
        - **414 URI Too Long** → URL is too long.
        - **415 Unsupported Media Type** → Wrong `Content-Type`.
        - **416 Range Not Satisfiable** → Invalid range in request.
        - **417 Expectation Failed** → Server can’t meet `Expect` header requirements.
        - **418 I’m a teapot** → Joke status code (RFC 2324, not used in real servers).
        - **421 Misdirected Request** → Request sent to wrong server.
        - **422 Unprocessable Entity** → Well-formed request but semantic errors.
        - **423 Locked** → Resource locked (WebDAV).
        - **424 Failed Dependency** → Request failed because of another failure.
        - **425 Too Early** → Request replay risk.
        - **426 Upgrade Required** → Client must use a newer protocol.
        - **428 Precondition Required** → Request requires conditions.
        - **429 Too Many Requests** → Rate limiting exceeded.
        - **431 Request Header Fields Too Large** → Headers too big.
        - **451 Unavailable For Legal Reasons** → Blocked by legal demand.
    - **5xx (Server Error):** The server failed to fulfill a valid request.
        - **500 Internal Server Error** → General server error.
        - **501 Not Implemented** → Method not supported.
        - **502 Bad Gateway** → Invalid response from upstream server.
        - **503 Service Unavailable** → Server overloaded or under maintenance.
        - **504 Gateway Timeout** → Upstream server didn’t respond.
        - **505 HTTP Version Not Supported** → Unsupported HTTP version.
        - **506 Variant Also Negotiates** → Server misconfiguration (negotiation loop).
        - **507 Insufficient Storage** → Server out of storage (WebDAV).
        - **508 Loop Detected** → Infinite loop in request processing (WebDAV).
        - **510 Not Extended** → Further extensions required.
        - **511 Network Authentication Required** → Client must authenticate to use network
- **Reason Phrase (or Status Text): `OK`**
This is a short, human-readable text that summarizes the meaning of the status code. For a `200` status code, the phrase is "OK". For a `404`, it's "Not Found".

---

### **2. The Headers**

These are key-value pairs that provide the client with metadata about the response. They follow the status line and come before the body. Headers convey information like the type of content being sent, the server software, caching instructions, and more.

### Common Response Headers:

- **Server** → Identifies server software.
    
    Information about the web server software that handled the request.
    
    Example: `Server: Apache/2.4.1 (Unix)` or `Server: nginx/1.18.0` or `Server: Apache/2.4.52 (Ubuntu)`
    
    ---
    
- **Content-Type** → Describes format of the response body.
    
    This is a crucial header that tells the browser the **media type (MIME type)** of the resource in the response body. In this case, it's an HTML document. Other examples include `application/json`, `image/jpeg`, or `application/pdf`. The `charset=UTF-8` part specifies the character encoding.
    
    Example: `Content-Type: application/json; charset=UTF-8`
    
    ---
    
- **Content-Length** → Size of the response body in bytes.
    
    The size of the response body in bytes. This lets the browser know how much data to expect, which is useful for tracking download progress.
    
    Example: `Content-Length: 1256`
    
    ---
    
- **Set-Cookie** → Tells client to store cookies.
    
    Instructs the client to store a cookie(s) that will be sent back with future requests to this server. This is how sessions and user tracking are implemented.
    
    Example : `Set-Cookie: sessionId=abc123; expires=Wed, 21 Oct 2022 07:28:00 GMT; Secure; HttpOnly`
    
    ---
    
- **Cache-Control** → Defines caching rules.
    
    Directives for how the response can be cached by the client (browser) or intermediate proxies. This is critical for web performance.
    
    - Example: `Cache-Control: max-age=3600` (cache for 1 hour)
    - Example: `Cache-Control: no-cache, no-store, must-revalidate`
    
    ---
    
- **Date** → Time when the response was generated.
    
    The date and time the response was generated by the server
    
    Example: `Date: Tue, 16 Sep 2025 12:00:00 GMT`
    
    ---
    
- **Connection**
    
    This header indicates whether the network connection will be closed after the response is complete or kept open for future requests.
    
    Example: **`Connection: close`**
    
    ---
    
    - **Location**: Used with **3xx (redirection)** responses to tell the client where to go next.
        - Example: `Location: https://www.newdomain.com/new-page.html`

---

### **3. The Response Body**

This is the main content of the response—the actual data that was requested. The body is separated from the headers by a single blank line.

- For a successful `GET` request to a webpage, the body contains the **HTML**.
- For an API request, the body is often **JSON** or **XML** data.
- For an image request, the body is the raw binary data of the **image file**.

The `Content-Type` header is essential here because it tells the client how to interpret this raw data. Without it, the browser wouldn't know if the bytes it receives are HTML, a PNG image, or a PDF file

Not all responses have a body. For example, responses to `HEAD` requests or a `204 No Content` response will have an empty body

---

## Common HTTP Methods

HTTP methods, sometimes called HTTP verbs, are the action that the client wants to perform on a specific resource. They are a fundamental part of the HTTP protocol and are essential for building RESTful APIs.

### **The Concept of "Safety" and "Idempotence"**

Before we list the methods, it's crucial to understand two key properties:

- **Safe Methods:** A method is considered **"safe"** if it does not alter the state of the server in any significant way. In other words, safe methods are intended only for retrieving data, not for changing it. `GET` and `HEAD` are safe methods. Safe methods can be cached and pre-fetched by bots without risk.
- **Idempotent Methods:** A method is **"idempotent"** if making multiple identical requests has the same effect on the server as making a single request. This is a crucial property for network reliability, allowing clients to safely retry a request if they don't receive a response without worrying about causing duplicate side effects,  This doesn't mean the response will always be identical (e.g., a second `DELETE` request might return a "Not Found" error), but the server's state will be the same as it was after the first request

## **The Most Common HTTP Methods (CRUD)**

### **1. GET (READ)**

The `GET` method is used to retrieve data from a server. It is the most common method on the web, It should only fetch data and not cause any side effects on the server

- **Action:** Read
- **Use Case:** When you visit a webpage, your browser sends a `GET` request to fetch the HTML, CSS, JavaScript files or Images, Video, Audio files . It's also used to request data from an API, like getting a list of products.
- **Request Body:** Typically has no request body.
- **Response Body:** Yes, the server returns the requested data (e.g., HTML, JSON, an image).
- **Safe:** Yes. It's a read-only operation.
- **Idempotent:** Yes. Requesting the same resource multiple times won't change it.
- **Example:** `GET /products/123` retrieves details for product 123.

### **2. POST (CREAT)**

The `POST` method is used to submit data to a server to create a new resource.

- **Action:** Create
- **Use Case:** Submitting a registration form, posting a comment on social media, or uploading a file. The data is sent in the body of the request.
- **Request Body:** Yes, contains the data for the new resource or the data to be processed (e.g., form data, JSON, XML).
- **Response Body:** Usually, the response includes a body containing the newly created resource or the result of the operation.
- **Safe:** No. It changes the server's state by adding new data.
- **Idempotent:** No. Sending the same `POST` request twice will create two separate resources
- **Example:** `POST /users` with a body of `{"name": "John"}` creates a new user. `POST /orders` submits a new order.

### **3. PUT (UPDATE)**

**Purpose:** **Replace** a resource entirely. The client sends a new version of the resource for a known URL. If the resource exists, it is updated. If it does not exist, it is often created.

- **Action**: Entirely Update
- **Use Case:** Replacing an entire file in a filing cabinet with a new, updated version.
- **Request Body:** Yes, contains the complete new version of the resource.
- **Response Body:** May or may not have a body.
- **Safe:** No. It modifies a resource on the server.
- **Idempotent:** Yes. Sending the same `PUT` request multiple times will result in the same final state for the resource
- **Example:** `PUT /products/123` with a full JSON object of the product will completely replace the data for product #123.

### **4. PATCH (UPDATE)**

**Purpose:** **Partially update** a resource. The client sends only the changes that need to be applied, not the entire resource. This is more efficient than `PUT` for large resources.

- **Action**: **Partially** Update
- **Use Case:** Updating just a single field, like changing a user's email address without sending their entire profile. This is more efficient than `PUT` as it requires sending less data
- **Request Body:** Yes, but it contains instructions (e.g., a JSON Patch document) on how to modify the resource, not the full resource itself.
- **Response Body:** Usually contains the updated resource.
- **Safe:** No. It modifies a resource.
- **Idempotent:** No, not necessarily. A `PATCH` request could be designed to be idempotent (e.g., "set email to '[a@b.com](mailto:a@b.com)'"), but it could also be non-idempotent (e.g., "add 1 to this value").
- **Example:** `PATCH /products/123` with a body of `{"op": "replace", "path": "/price", "value": 29.99}` would only update the price of product #123.

### **5. DELETE**

The `DELETE` method is used to remove a specified resource from the server

- **Action:** Delete
- **Use Case:** Deleting a user's account, a blog post, or a photo.
- **Request Body:** Usually has no body, though it can in some complex scenarios.
- **Response Body:** May or may not have a body. Often, a success status is returned with no content.
- **Safe:** No. It changes the server's state.
- **Idempotent:** Yes. Deleting a resource once has the same effect on the server's state as deleting it multiple times (it remains deleted)
- **Example:** `DELETE /products/123` removes product #123.

### **6. HEAD**

Identical to a `GET` request, but it only asks for the response headers and not the response body. It's useful for checking if a resource exists or getting its metadata (like `Content-Length` or `Last-Modified`) without downloading the entire file. It is safe and idempotent.

- **Safe?** Yes.
- **Idempotent?** Yes.
- **Request Body:** No.
- **Response Body:** No.
- **Example:** `HEAD /large-video.mp4` would return headers like `Content-Length` and `Content-Type` so the client can decide whether to download it, without actually transferring the file.

### **7.** OPTIONS

**Purpose:** Used to **describe the communication options** for the target resource. It is primarily used to determine what HTTP methods and headers are supported by the server for a given URL. This is a key part of CORS (Cross-Origin Resource Sharing).

- **Safe?** Yes.
- **Idempotent?** Yes.
- **Request Body:** No.
- **Response Body:** Yes, typically describing the options.
- **Example:** A browser will send an `OPTIONS /api/users` request before a potential `POST` request to check if the cross-origin `POST` is allowed. The server responds with headers like `Access-Control-Allow-Methods: GET, POST, PUT`.
