Shorterloop Website Network Analysis

-Objective The objective of this task was to understand how a website loads in the browser and how DNS converts a domain name into an IP address.

-Website Used Website: https://shorterloop.com

alt text

✅Step 1: Open Chrome DevTools Network Tab -Open Chrome -Go to shorterloop.com -Press F12 -Click Network Tab -Press Ctrl + R to reload

✅Step 2: DNS Lookup Using Terminal -Opened Command Prompt and ran nslookup command.

-Command Used: nslookup shorterloop.com

Output: Server: UnKnown Address: 192.168.1.1

Non-authoritative answer: Name: shorterloop.com Address: 76.76.21.21

nslookup shorterloop.com → 76.76.21.21


✅Step 3: Network Requests Found Request 1: GET / (Main Page) Status: 200 OK Type: document (HTML) Header: server: Vercel How to find it:

Open Network Tab Click the first row "/" Click Headers tab on right side Check Request Method = GET Check Status Code = 200 OK Scroll to Response Headers Find server: Vercel

alt text

✅ Git Commands Used -git init -git add . -git commit -m "Add network analysis task" -git remote add origin -git branch -M main -git push -u origin main