The following are some examples of web applications:

* Webmail such as Tutanota, Protonmail, Outlook, and Gmail
* Online office suites such as Microsoft Office 365 (Word, Excel, and PowerPoint), Google Drive (Docs, Sheets, and Slides), and Zoho Office (Writer, Sheet, and Show)
* Online shopping such as Amazon.com, AliExpress, and Etsy

Consider an online shopping application. The web application will read the data about the products and their details from a database server. A database is used to store information in an organized way. Examples include information about products, customers, and invoices. A database server is responsible for many functions, including reading, searching, and writing to the database. The online shopping web application might need more than one database to access, for example:

* Products database: This database contains details about the products, such as name, images, specifications, and price.
* Customers database: It contains all details related to customers, such as name, address, email, and phone number.
* Sales database: We expect to see what each customer has purchased and how they paid in this database.

<img width="1194" alt="Screenshot 2024-01-21 at 7 39 14 AM" src="https://github.com/Christina00101/CyberSecPath/assets/155734132/26ccef3f-9376-43be-aeee-e7ffd11a1db5">

In the simplest version, the search will take four steps:

* The user enters an item name or related keywords in the search field. The web browser sends the search keyword(s) to the online shopping web application.
* The web application queries (searches) the products database for the submitted keywords.
* The product database returns the search results matching the provided keywords to the web application.
* The web application formats the results as a friendly web page and returns them to the user.

There are a few main categories of common attacks against web applications:

* Log in at the website: The attacker can try to discover the password by trying many words. The attacker would use a long list of passwords with an automated tool to test them against the login page.
* Search for the product: The attacker can attempt to breach the system by adding specific characters and codes to the search term. The attacker’s objective is for the target system to return data it should not or execute a program it should not.
* Provide payment details: The attacker would check if the payment details are sent in cleartext or using weak encryption. Encryption refers to making the data unreadable without knowing the secret key or password.

# Identification and Authentication Failure

Example weaknesses include:
* Allowing the attacker to use brute force, i.e., try many passwords, usually using automated tools, to find valid login 
credentials.
* Allowing the user to choose a weak password. A weak password is usually easy to guess.
* Storing the users’ passwords in plain text. If the attacker manages to read the file containing the passwords, we don’t want them to be able to learn the stored password.

<img width="629" alt="Screenshot 2024-01-21 at 7 46 25 AM" src="https://github.com/Christina00101/CyberSecPath/assets/155734132/47791a60-164d-4271-806f-03eb307c4b56">

# Broken Access Control

Access control ensures that each user can only access files (documents, images, etc.) related to their role or work.

* Failing to apply the principle of the least privilege and giving users more access permissions than they need. For example, an online customer should be able to view the prices of the items, but they should not be able to change them.
* Being able to view or modify someone else’s account by using its unique identifier. For example, you don’t want one bank client to be able to view the transactions of another client.
* Being able to browse pages that require authentication (logging in) as an unauthenticated user. For example, we cannot let anyone view the webmail before logging in.

# Injection

An injection attack refers to a vulnerability in the web application where the user can insert malicious code as part of their input. One cause of this vulnerability is the lack of proper validation and sanitization of the user’s input.

# Cryptographic Failures

Examples of cryptographic failures include:

* Sending sensitive data in clear text, for example, using HTTP instead of HTTPS. HTTP is the protocol used to access the web, while HTTPS is the secure version of HTTP. Others can read everything you send over HTTP, but not HTTPS.
* Relying on a weak cryptographic algorithm. One old cryptographic algorithm is to shift each letter by one. For instance, “TRY HACK ME” becomes “USZ IBDL NF.” This cryptographic algorithm is trivial to break.
* Using default or weak keys for cryptographic functions. It won’t be challenging to break the encryption that used 1234 as the secret key.


