# CS472 Computer Networks Syllabus

*Updated: 12/14/2026*

## Instructor Information

Dr. Brian Mitchell, Office 1134
Email: [bmitchell@drexel.edu](mailto:bmitchell@drexel.edu)

## Course Objectives

Introduction to computer networking theory, applications, and programming, focusing on large heterogeneous networks. Broad top-down introductions to computer networking concepts including distributed applications, socket programming, operating systems, router support, router algorithms, and sending bits over congested, noisy and unreliable communication links.

This is a hands-on course. The lectures will have tooling and programming demonstrations and you will be expected to do similar things for homework and project assignments.

## Student Expectations / Prerequisites

This is a hands-on computer science systems class. As such, students must be comfortable programming in C, since all programming work in this course is done in C. Students should also have access to and plan to use a Linux environment to complete required coursework. You may choose the Linux environment that you want to use for development. Acceptable options are Tux (CCI's Linux cluster) or a local VM on your personal computer. Please note that if you choose to run your own virtual machine you will be responsible for supporting it. Some good suggestions for free local virtual machine solutions include OrbStack for macOS, which is what I use. Note that OrbStack is commercial software but they provide a free license for personal, non-commercial work. Windows users may use the Windows Subsystem for Linux (WSL).

## Office Hours

I conduct office hours both in person and virtually. My office hours for the term, both in-person and virtual over Zoom, will be posted on Canvas under the Office Hours tab.

## Topics

- Introduction: OSI Reference Model, TCP/IP Intro, RFCs, Socket Review
- Network Definition (and evolution)
- Network Concepts (packet and network switching, latency, resiliency, packets, encapsulation, etc.)
- Network Standards (e.g., RFCs)
- Network Protocols and PDUs
- OSI Conceptual Reference Architecture
- Concrete IP Network Architecture: Ethernet, TCP/IP, UDP/IP, IPv4, IPv6
- IP Addressing (IP Address Classes, CIDR, ports, NAT, etc.)
- Socket Programming (Systems Programming)
- Higher Level Network Programming (HTTP Frameworks, gRPC)
- Application Layer: HTTP, FTP, DHCP, DNS
- Transport Layer: TCP and UDP, Deep Dive into TCP
- Network Layer: Deep Dive into IP
- Link Layer (frames, error detection, Ethernet)
- Network Security: TLS
- Routing
- Modern Network Considerations (WiFi and Mobile)
- Software Defined Networks (including Cloud Networking)

## Expected Learning

By the end of this course students should be expected to have a solid grasp of:

- Various networking protocols, and how these protocols work together
- The OSI and TCP/IP Reference Models
- Key network addressing concepts: IP addresses, CIDR, MAC addresses
- The difference between connectionless and connection-oriented protocols
- How protocols are designed and support each other, both horizontally and vertically
- Modern network architecture concerns: security, reliability, resiliency, congestion
- How data gets routed around networks and different types of routing protocols
- Key aspects of virtual and physical network hardware: routers, switches, WiFi, etc.
- Hands-on building of several different types of network protocols via the socket API

## Textbook

Starting in 2024, I no longer require a course textbook. For students who benefit from having one, I highly recommend the book below.

*Computer Networking: A Top-Down Approach*, Kurose & Ross, 8th Edition. If you can find the 7th edition cheaper you should be fine.

We will start off with a broad overview of computer networks and then traverse topics starting at the high level (network concerns closest to the application), then work down the stack to the data link layer, covering how bits flow over the network.

The free online resources listed below will also be helpful in this course. They are also linked in our Canvas course.

- [Computer Networks: A Systems Approach](https://book.systemsapproach.org/)
- [Computer Networking: Principles, Protocols and Practice](https://github.com/cnp3/ebook/releases/download/draft-3rd/CNP3-2021.pdf)
- [Beej's Guide to Network Programming Using Internet Sockets](https://beej.us/guide/bgnet/)

## Tools (get these installed in your OS)

- "Unix" command line tools, e.g., `netstat`, `arp`, `traceroute`, `ifconfig`, etc.
- Git, plus a GitHub account (you will provide your username in Week 1 so your course repository can be created)
- Wireshark
- C programming environment (I use VS Code with gcc on my machine)
- Toward the end of the term we will be using GNS3 for a course routing lab. You do not need to install this on your computer, as CCI-provided virtual machines will be available for the lab.

## Programming Expectations

The full title of this course is Computer Networks: Theory, Applications, and Programming. As such, this course will require you to use a systems programming language to get practical hands-on experience working with network protocols. I will be using C in this course, and all homework must be completed in C. Many of the assignments will provide you with scaffolded code in C to get you started. We will be reviewing C programming concepts around socket programming and buffer manipulation in class in case you need to dust off your C skills.

Throughout this course I will also be demonstrating some newer systems programming languages that have strong networking support, such as Go and Rust.

## Using AI in This Course

AI tools are part of how software gets built now, and I expect you to use them in this course. The goal is to use AI as a learning tool rather than a completion tool. Ask it to explain a concept, to help you read an RFC, a Wireshark capture, or a protocol trace, to figure out why your code hangs, or to quiz you on why a protocol works the way it does. Used that way, AI is one of the best learning tools you have, and the assignments are designed with that in mind.

The assignments put most of the points on work that only you can produce. Code is a smaller share of each grade, and the rest comes from predictions you commit before running experiments, evidence from your own runs (personalized parameters and random keys mean nobody else's numbers will match yours), and explanations tied to your own code and results. Here is how that plays out:

- **NTP:** the two protocol design investigations are built around AI-assisted exploration. They are graded on the quality of your questions, how your understanding develops, and how well you connect it back to your own code and test results.
- **Crypto Echo:** the Wireshark analysis and break-it investigation are designed for AI-assisted learning. Use AI to help read hex from your capture, explain modular inverses or Diffie-Hellman, or write a small decrypt script, then check what it tells you against your own capture.
- **dp Project:** code is 20% of each part's grade. Most of the points come from test evidence and from interpreting traces generated with your personalized parameters.

You are responsible for everything you submit. Check what an AI tells you against your own results and a second source, and make sure you can explain every line of code you turn in. An AI can probably fill in the TODO functions for you, but you won't be able to explain your own traces, and answers that don't match your own evidence earn little credit. The in-class quizzes are where it is just you, and they include questions about your assignments, such as explaining a short dp trace. My advice is to use AI the way a good engineer does, to go faster and understand more, but never to skip the understanding.

## Course Assignments

This course mainly consists of programming assignments that have both a programming and a non-programming component, along with a video review of foundational concepts and a hands-on networking lab where you configure virtual software routers. All assignment directions, starter code, and supporting files are in the course GitHub repository at <https://github.com/ArchitectingSoftware/CS472-Class-Files>. Each assignment has its own folder, and the README in that folder is the official set of directions, so read it fully before you start. All work is submitted through your private course repository, as described in Submitting Your Work below. The due dates below are tentative. Assignments are due at 11:59 PM on Friday of the listed week, and any changes will be announced on Canvas.

| # | Assignment | Tentative Due |
|---|---|---|
| 1 | Video Review: Background and History of the Internet | Week 2 |
| 2 | Protocol Practice: Network Time Protocol | Week 4 |
| 3 | Sockets 101: Crypto Echo | Week 6 |
| 4a | Course Project: dp Part 1, Reliable Delivery over UDP | Week 8 |
| 4b | Course Project: dp Part 2, Streams and Head-of-Line Blocking | Week 10 |
| 5 | In-Class Network Routing Lab | Week 11 (finals week) |

### Submitting Your Work

All course deliverables must be submitted to a private GitHub repository that I provide for you in this course's GitHub organization. During Week 1 you will fill out a survey with your GitHub username. I then create your private repository, and you will receive a GitHub invitation to it that you need to accept within 7 days, before it expires. Each assignment goes in its own folder in that repository, as described in the assignment's README.

Work submitted any other way, such as by email, as a Canvas upload, or in a personal repository, will not be graded. Until your work is in your course repository, it is treated as late under the late day policy.

You are responsible for what is in your repository. You can push to it as many times as you like, so every time you submit, open your repository on GitHub and check that everything you meant to submit is actually there. If anything is missing, commit and push it. Work that exists only on your computer was not submitted, and "I forgot to commit that" is not an exception.

Your commit history determines when you submitted. Student repositories are pulled automatically for grading at set times, and the date of your last commit to an assignment's folder is its submission time. Any commit after the due date makes that assignment late under the late day policy, so once you have submitted, don't commit to that assignment's folder again unless you intend to turn it in late. Commits made after an assignment can no longer be accepted are ignored, and it is graded as it was when the late window closed.

### 1. Video Review: Background and History of the Internet

[01-History-of-Internet](https://github.com/ArchitectingSoftware/CS472-Class-Files/tree/main/01-History-of-Internet), due Week 2

You'll watch a set of videos on how the Internet evolved and the background concepts the rest of the course builds on. You then complete the review described in the README.

### 2. Protocol Practice: Network Time Protocol

[02-ntp](https://github.com/ArchitectingSoftware/CS472-Class-Files/tree/main/02-ntp), due Week 4

This is your first hands-on protocol. You build an NTP client in C that constructs the 48-byte NTP request and sends it to a real time server over UDP. It then uses the four NTP timestamps to compute clock offset and round-trip delay. The assignment also includes two protocol design investigations and a short investigation into time in distributed systems.

### 3. Sockets 101: Crypto Echo

[03-crypto-echo](https://github.com/ArchitectingSoftware/CS472-Class-Files/tree/main/03-crypto-echo), due Week 6

You write a TCP client and server in C that exchange plaintext and encrypted messages using a custom PDU. A cryptography library is provided. After you implement the socket code and protocol, you analyze your session in Wireshark. You then play the eavesdropper by recovering the keys from your own capture, which sets up our discussion of how TLS 1.3 and QUIC handle key exchange.

### 4. Course Project: dp, Reliable Transport over UDP

[04-PROJ-dp](https://github.com/ArchitectingSoftware/CS472-Class-Files/tree/main/04-PROJ-dp)

You build dp (the Drexel Protocol), a QUIC-inspired transport protocol that runs on top of UDP. The project has two parts. Each part is its own assignment with its own starter code and grade, so a rough Part 1 won't hold you back on Part 2. Code is 20% of each part's grade. Most of the points come from test evidence and from interpretation questions you answer using traces from your own runs with your personalized parameters. Expect dp questions on the quizzes as well.

- **Part 1, Reliable Delivery over UDP** ([p1](https://github.com/ArchitectingSoftware/CS472-Class-Files/tree/main/04-PROJ-dp/p1)), due Week 8: connection setup and close, packet numbers, ACKs, timeouts and retransmission, duplicate detection, and fragmentation, all using stop-and-wait.
- **Part 2, Streams and Head-of-Line Blocking** ([p2](https://github.com/ArchitectingSoftware/CS472-Class-Files/tree/main/04-PROJ-dp/p2)), due Week 10: a sliding window with selective retransmission and multiple independent streams. It ends with an experiment that measures head-of-line blocking in a TCP-like single-stream mode against a QUIC-like multi-stream mode.

### 5. In-Class Network Routing Lab

[05-Network-Routing-Lab](https://github.com/ArchitectingSoftware/CS472-Class-Files/tree/main/05-Network-Routing-Lab), due Week 11 (finals week)

In Week 10 we run a hands-on routing lab in GNS3, where you configure virtual software routers. CCI provides the virtual machines, so you don't need to install GNS3 yourself. The lab is designed to be completed, or at least mostly completed, during class, with any remaining work due during finals week. Late days and late submissions do not apply to this lab. The README describes what to submit.

## Assignments, Due Dates and Your Late Day Bank

This course will have assignments spread out over the term as described above. Given my previous experience, students tend to have different levels of readiness, especially with background in programming. I will adjust deadlines for the whole class as necessary, based on my observation of student effort, the questions students ask, and attendance at office hours (mine or the TAs'). One-off deadline extensions are not possible, but I do realize that things come up from time to time. Assignments are typically due at the end of the week (11:59 PM on Friday).

You have a bank of 5 late days for the term, and you may use up to 2 of them on any single assignment without asking permission. If you submit an assignment later than your late days cover, either because your bank is empty or because you have already used 2 days on that assignment, you lose 20% of the maximum points for the first day, 35% for the second, and 50% for the third. Work more than 3 days past what your late days cover is not accepted.

Note that the late day bank is to accommodate students "when things come up" for whatever reason. This includes work deadlines, needs of other courses, sickness, unexpected travel, and so on. Think of late days as insurance, because once they are gone, they are gone. You do not need permission or a reason to use your late days, as long as you have days left in your bank and stay within the 2-day limit for that assignment.

The Network Routing Lab is the one exception. It is designed to be completed, or at least mostly completed, during the in-class lab in Week 10, with any remaining work due during finals week. Late days and late submissions do not apply to it.

## Expectations of Timely Communication for Hardships

If, for whatever reason, you find yourself struggling to keep up with course deliverables, it is important that you let me know right away, including your plan to get back on track. I am here to help you and am willing to be as flexible as possible, but my flexibility becomes very limited if you come to me weeks after one or more assignment deadlines have been missed with a hardship story expecting me to accept missing work without significant penalty, if at all.

## Grading Breakdown

- 70% homework, programming assignments, and labs
- 30% quizzes

| Grade | Range | Grade | Range | Grade | Range |
|---|---|---|---|---|---|
| A+ | 98-100 | A | 93-97 | A- | 90-92 |
| B+ | 87-89 | B | 83-86 | B- | 80-82 |
| C+ | 77-79 | C | 73-76 | C- | 70-72 |
| D | 60-69 | F | < 60 | | |

## Quizzes

There are five quizzes this term, given every other week, and each one covers the material from the two weeks before it. They are meant to be a quick check that reinforces your understanding of the course concepts rather than a high-stakes exam. The quizzes in Weeks 3, 5, 7, and 9 are taken online in class during the first 20 minutes. The final quiz opens at the end of Week 10 and is due during finals week (Week 11). Since it is taken outside of class, it is designed to be more involved than the in-class quizzes.

During the in-class quizzes you may use your own notes and any course-supplied materials, but you may not use AI models or chatbots of any kind. Being caught using an AI model during a quiz is an academic integrity violation.

| Quiz | When | Format |
|---|---|---|
| 1 | Week 3 | Online, in class, first 20 minutes |
| 2 | Week 5 | Online, in class, first 20 minutes |
| 3 | Week 7 | Online, in class, first 20 minutes |
| 4 | Week 9 | Online, in class, first 20 minutes |
| 5 | Opens end of Week 10, due Week 11 | Online, outside class |

### How Your Quiz Grade Is Calculated

Each quiz is worth 25 points, and your quiz grade is calculated in two steps.

1. **A very low score gets a boost.** I take the average of your four highest quiz scores. If 75% of that average is higher than your lowest quiz score, it replaces your lowest score. This protects you if you miss a quiz or have one really bad day.
2. **Your four best scores count fully and the fifth is extra credit.** After step 1, your quiz grade is the sum of your four highest scores plus half of your remaining score.

A perfect set of quizzes earns 100 points plus 12.5 points of extra credit, for a maximum of 112.5 out of 100. Your quiz grade is then weighted as 30% of your course grade.

**Example 1, all quizzes taken:** scores of 20, 20, 15, 10, and 20. The average of the four highest is 18.75, and 75% of that is 14.06. Since that is higher than 10, the 10 becomes 14.06. The four highest scores are now 20, 20, 20, and 15, which add up to 75. Half of the remaining 14.06 adds 7.03, for a quiz grade of 82.0.

**Example 2, one missed quiz:** scores of 20, 15, 20, 0, and 25. The average of the other four is 20, and 75% of that is 15, so the 0 becomes 15. The four highest scores are now 25, 20, 20, and 15, which add up to 80. Half of the remaining 15 adds 7.5, for a quiz grade of 87.5.

### Missed Quizzes

There are no makeups or retakes for quizzes. Step 1 above is how I account for the fact that things come up, so missing a single quiz costs you only a little. If you miss a second quiz, that zero becomes the score counted as extra credit, which means you effectively give up the extra credit. Missing three or more quizzes will have a material impact on your quiz grade.

## Rough Schedule

The following is a rough schedule for this course, by week:

| Week | Topic | Quiz |
|---|---|---|
| 1 | Introduction to Network Protocols | |
| 2 | Network Programming with Sockets (UDP and TCP) | |
| 3 | Internet and Networking Concepts | Quiz 1 (in class) |
| 4 | Application Layer Part 1: Concepts | |
| 5 | Application Layer Part 2: Deep Dive into the HTTP Protocol Suite | Quiz 2 (in class) |
| 6 | Transport Layer Concepts | |
| 7 | Transport Layer: Deep Dive into TCP and UDP | Quiz 3 (in class) |
| 8 | Network Layer: IP Concepts | |
| 9 | Network Layer: Routing Protocols | Quiz 4 (in class) |
| 10 | In-Class Networking Lab | Quiz 5 opens |
| 11 | Finals Week | Quiz 5 due |

## University Policies

This course follows university, college, and department policies, including but not limited to:

- [Academic Integrity, Plagiarism, Dishonesty and Cheating Policy](http://www.drexel.edu/provost/policies/academic_dishonesty.asp)
- [Student Life Honesty Policy from Judicial Affairs](http://www.drexel.edu/provost/policies/academic-integrity)
- [Students with Disability Statement](http://drexel.edu/oed/disabilityResources/students/)
- [Course Add/Drop Policy](http://www.drexel.edu/provost/policies/course-add-drop)
- [Course Withdrawal Policy](http://drexel.edu/provost/policies/course-withdrawal)
- [Department Academic Integrity Policy](http://drexel.edu/cci/resources/current-students/undergraduate/policies/cs-academic-integrity/)
- [Drexel Student Learning Priorities](http://drexel.edu/provost/assessment/outcomes/dslp/)
- [Office of Disability Resources](http://www.drexel.edu/ods/student_reg.html)

Students requesting accommodations due to a disability at Drexel University need to request a current Accommodations Verification Letter (AVL) in the ClockWork database before accommodations can be made. These requests are received by Disability Resources (DR), who then issues the AVL to the appropriate contacts. For additional information, visit the DR website at [drexel.edu/oed/disabilityResources/overview/](https://drexel.edu/oed/disabilityResources/overview/), or contact DR by phone at 215.895.1401 or by email at [disability@drexel.edu](mailto:disability@drexel.edu).

## Course Change Policy

The instructor may, at their discretion, change any part of the course during the term, including assignments, grade breakdowns, due dates, and the schedule. Such changes, along with other announcements such as class cancellations, will be communicated to students via the Canvas Announcements page, which should be checked regularly and frequently.
