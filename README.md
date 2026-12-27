# Hi, I'm Billy Patrick

I build full-stack web apps in Tanzania, mostly for small businesses, healthcare and public services.
I finished my BSc in Information Technology at the Institute of Finance Management (IFM) in Dar es Salaam
in 2026. I'm also a Cisco Certified Network Associate, which helps me understand the networks these
systems run on.

## Tech I work with

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Cisco CCNA](https://img.shields.io/badge/Cisco_CCNA-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)

- Frontend: React and React Router, responsive layouts, interfaces in English and Swahili
- Backend: Node.js and Express, REST APIs, live updates with Server-Sent Events
- Databases: MySQL and MariaDB, including schema design, transactions and row locking
- Networking (CCNA): TCP/IP, IPv4 and IPv6 addressing and subnetting, VLANs, routing and switching, basic network security
- Security: bcrypt password hashing, JWT sessions, role-based access control
- Testing: automated unit and API tests, load testing

## Education and certifications

- BSc Information Technology, Institute of Finance Management (IFM), Dar es Salaam, 2026
- Cisco Certified Network Associate (CCNA)

## WekaOrder

WekaOrder is an online ordering platform for small businesses in Tanzania, live at
[wekaorder.billybuilds.co.tz](https://wekaorder.billybuilds.co.tz). A seller opens a shop in about a
minute and shares one link or a QR poster. Customers order from their phone without installing an app
or making an account, and the order shows up in the seller's dashboard.

![WekaOrder screens: shop page, guest checkout, seller dashboard and an order with its WhatsApp message](assets/wekaorder-app.jpg)

- Every seller gets a shop page with product photos, variants, stock and delivery areas.
- Customers check out as guests, choose pickup or delivery, and pay the seller directly by mobile money.
- Sellers get a push notification for each new order, and WhatsApp status messages ready to send.
- Sellers can make discount codes, each with its own share link.
- AI msaidizi reads a customer's WhatsApp message and turns it into a draft order for the seller to check.
- There are sales reports in PDF and CSV, a customer list and shop visit stats.
- It installs on a phone like an app (PWA), and the interface is in Swahili.

Built with React 19, Node.js and Express, MySQL, and a PWA with Web Push.

The source code is private. The app is live, and it is free for sellers for now.

## Barazani

Barazani is a web app where people outside Tanzania book live Swahili lessons with tutors in Tanzania,
and take them in a video room on the same site. It is a portfolio project, so the tutors are invented
and all payments use demo money.

[Try the demo](https://billybuilds-tech.github.io/barazani-demo/). It runs in your browser without a server, so the other
person in the lesson is a script.

![Barazani front page: tutors sit on a bench with their names and prices, beside a door showing 16:00 in London and 19:00 in Dar es Salaam](assets/barazani-front-page.png)

- Move the time on the front page and the tutors who are free then sit down on the bench.
- Every time is shown on both people's clocks, and also the way Swahili speakers count the hours.
- Two learners can't book the same hour. The database refuses it, even when both press the button at once.
- The price is held until a day after the lesson. Then the tutor is paid, unless the learner reports a problem first. If the tutor never came, the learner gets it back.
- In the room they talk over video, share a screen, chat and write down new words, which the learner keeps.
- The interface is in English and Swahili.
- It has 106 automated tests. One opens two browsers and runs a whole lesson between them.

![Barazani lesson room: the tutor, drawn because the camera is off, and a list of words from the lesson with their meanings](assets/barazani-lesson-room.png)

Built with React, TypeScript, Node.js with Hono, PostgreSQL, WebSockets and WebRTC.

The source code is private. If you would like to read it, email me and I will give you access.

## Online Blood Banking System

My final year project at IFM (2025/2026). It connects blood donors, recipients, blood banks and a
Blood Bank Manager across Tanzania.

- It shows live blood stock across banks, with a search by ABO/Rh compatibility.
- The blood bank screens donors' health, records deferrals and confirms each donor's blood group.
- An urgent appeal reaches only the donors who can donate that day.
- Transfers between banks run inside database transactions, so a unit is never lost or counted twice.
- Notifications arrive in real time, and the app works in English and Swahili.
- It has 21 unit tests and 40 API tests, and I load tested it with 25 concurrent users.

Built with React 19, Node.js and Express, MySQL, JWT and Server-Sent Events.

The [source code](https://github.com/billybuilds-tech/online-blood-banking-system) is public. I can show
a live demo on request.

## Contact

- Website: [wekaorder.billybuilds.co.tz](https://wekaorder.billybuilds.co.tz)
- Business email: info@billybuilds.co.tz
- Email: billypatrick159@icloud.com
