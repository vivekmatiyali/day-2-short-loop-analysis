Shorterloop Website Network Analysis

-Objective The objective of this task was to understand how a website loads in the browser and how DNS converts a domain name into an IP address.

-Website Used Website: https://shorterloop.com

<img width="1366" height="768" alt="network" src="https://github.com/user-attachments/assets/9e51b70e-d813-44bb-a938-3691c9ac6c15" />


✅Step 1: Open Chrome DevTools Network Tab -Open Chrome -Go to shorterloop.com -Press F12 -Click Network Tab -Press Ctrl + R to reload

✅Step 2: DNS Lookup Using Terminal -Opened Command Prompt and ran nslookup command.

-Command Used: nslookup shorterloop.com

Output: Server: UnKnown Address: 192.168.1.1

Non-authoritative answer: Name: shorterloop.com Address: 76.76.21.21

nslookup shorterloop.com → 76.76.21.21
<img width="1366" height="768" alt="DNS" src="https://github.com/user-attachments/assets/3d2675e2-b249-498b-964e-3d593bd5e192" />



✅Step 3: Network Requests Found Request 1: GET / (Main Page) Status: 200 OK Type: document (HTML) Header: server: Vercel How to find it:

Open Network Tab Click the first row "/" Click Headers tab on right side Check Request Method = GET Check Status Code = 200 OK Scroll to Response Headers Find server: Vercel

<img width="1366" height="768" alt="get req" src="https://github.com/user-attachments/assets/c7859765-5c6a-4664-b5a7-cef3191fe742" />


✅ Git Commands Used -git init -git add . -git commit -m "Add network analysis task" -git remote add origin -git branch -M main -git push -u origin main
