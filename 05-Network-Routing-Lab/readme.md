# Network Routing Lab

In our final class we will build and configure software routers in GNS3. You'll start by setting up FRR routers in Docker and routing between two networks with static routes. Then you'll replace those static routes with OSPF and watch the routers learn the network on their own.

## Documents

All of the lab documents are PDFs in this folder.

| Document | Description |
|---|---|
| [Lab guide](https://github.com/ArchitectingSoftware/CS472-Class-Files/blob/main/05-Network-Routing-Lab/cs472-router-lab.pdf) | The full lab instructions. Parts 1 and 2 are required. Part 3 (multi-area OSPF) is optional and not graded, so try it if you want to learn more about how larger networks are put together. |
| [vtysh quick guide](https://github.com/ArchitectingSoftware/CS472-Class-Files/blob/main/05-Network-Routing-Lab/vtysh-help.pdf) | A quick reference for the router command line. Keep it open while you work. It covers moving between modes, viewing and saving your configuration, and how to fix mistakes with the `no` command. |
| [Lab report template](https://github.com/ArchitectingSoftware/CS472-Class-Files/blob/main/05-Network-Routing-Lab/cs472-router-lab-report-template.pdf) | Has a spot for every lab report item, in the same order as the lab guide. Fill it in as you work, then submit it as a PDF. |
| [Team member form](https://github.com/ArchitectingSoftware/CS472-Class-Files/blob/main/05-Network-Routing-Lab/cs472-router-lab-team-member-form.pdf) | Only for team members who are not submitting the full lab report. |

Editable Word versions of the lab report template and team member form are available on Canvas, and they are the easiest way to fill these in.

## Working Alone or in a Team

You may work alone or in a team of up to 3 people. All students must submit something, because grading is driven by each student's own submission. Please use the provided templates above to structure your submissions.

- **Working alone:** submit your completed lab report template as a PDF.
- **Working in a team:** choose one member to submit the completed lab report template as a PDF, with every team member's name and Drexel user ID listed on the first page. Every other team member submits the team member form as a PDF, naming the teammate who submitted the full lab report.

## What to Submit

Each item in the lab report is a screenshot of your own output, and some also ask for a short answer you copy straight from that screen. As you work through the lab, the blue **Lab report item** boxes tell you exactly when to take each screenshot.

> **Important:** Make sure your router hostnames include your Drexel user ID (for example `R1-abc123`) as described in the lab, because router screenshots without it will not receive credit. Teams should use the ID of the member who submits the report.
