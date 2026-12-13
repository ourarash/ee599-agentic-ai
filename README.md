# EE 599: Designing and Building Autonomous AI Agents

Course materials for Fall 2026 at the University of Southern California. Instructor: Arash Saifhashemi.

- [USC course listing: EE 599](https://classes.usc.edu/term/20263/catalogue/course/EE599)

The course develops agent loops, structured tool calls, MCP interoperability, workflow orchestration, evaluation, retrieval, and memory through Python examples. Familiarity with Python, HTTP APIs, and Git is recommended.

## Course PDFs

- [Syllabus](syllabus.pdf)

| Session | Lecture |
|---|---|
| 1 | [LLMs, reasoning, and the agent loop](lectures/01-llm-agent-foundations.pdf) |
| 1 supplement | [Pydantic and structured outputs](lectures/01-supplement-pydantic.pdf) |
| 2 | [Frameworks, tools, and testing](lectures/02-frameworks-tools-testing.pdf) |
| 3 | [Interoperability with MCP](lectures/03-mcp-interoperability.pdf) |
| 4a | [Application-controlled agent workflows](lectures/04a-application-controlled-agent-workflows.pdf) |
| 4b | [Scaling agent systems](lectures/04b-scaling-agent-systems.pdf) |
| 5 | [LangGraph fundamentals](lectures/05-langgraph-fundamentals.pdf) |
| 6 | [Evaluating agentic workflows](lectures/06-evaluating-agentic-workflows.pdf) |
| 7 | [RAG and research agents](lectures/07-rag-and-research-agents.pdf) |
| 8 | [Research agents](lectures/08-research-agents.pdf) |
| 9 | [Memory and persistence](lectures/09-memory-and-persistence.pdf) |
| 10 | [Incident diagnosis and repair agents](lectures/10-incident-diagnosis.pdf) |

Session numbers follow the course schedule. PDFs are added as the corresponding materials become available. References and figure credits appear in the slides. Hidden teaching slides are omitted from the PDF exports, so printed slide numbers may have gaps.

## Assignments and project

Starter code and assignment instructions live in separate public repositories:

- [HW0: Pydantic](https://github.com/ourarash/agentic_hw0)
- [HW1: Agent loop and MCP](https://github.com/ourarash/agentic_hw1)
- [HW2: Job radar and workflows](https://github.com/ourarash/agentic_hw2)
- [HW3: LA visit planner with RAG](https://github.com/ourarash/agentic_hw3)
- [Semester project instructions](https://github.com/ourarash/agentic_project)

The exercises progress from validating structured data to running tool-using agents, organizing work with explicit state, and retrieving evidence for answers. Follow each assignment's README for its dependencies, setup, and tests.

## Student projects — Fall 2026

A showcase of Fall 2026 student work, starting with a selection of distinctive applications. Titles link to the current course repositories; some require GitHub access. **—** means no presentation link was found.

| Project / GitHub | Student | Video | Brief description |
|---|---|---|---|
| [AutoML Research Engineer (AMRE)](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-parastooaziz) | Parastoo Azizeddin | [Watch](https://youtu.be/SoWgd8IX3F8) | Creates specialist AI workers to investigate brain-signal models, run bounded ML experiments, and propose changes for review. |
| [CPU Microarchitecture Research & Experiment Assistant](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-jeremycai99) | Jeremy Cai | [Watch](https://youtu.be/8jA5h4fzCHc) | Finds architecture papers, proposes CPU simulator changes, and runs gem5 experiments so an architect can compare measured results. |
| [Shadow Display Agent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-zzqxaut) | Zhongqi Zhao | [Watch](https://youtu.be/TZNrr_ORp44) | Controls Android shopping and delivery apps on a separate virtual display, pausing for sensitive steps such as login or payment. |
| [bluffcheck](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-woo0kim) | Wooyoung Kim | [Watch](https://youtu.be/NHL_dKf4hbk) | Checks research claims against papers and can launch approved reproduction experiments on a GPU server. |
| [Sat-Locus Scout](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-glonghit-wq) | Gaston Longhitano | [Watch](https://youtu.be/r4zZp4VDtJU) | Selects usable satellite images for a study area and exports an evidence pack with image-quality measurements, buildings, roads, and source citations. |
| [AudioQA](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-qixin-xiao) | Qixin Xiao | [Watch](https://youtu.be/V2F2QyqPhlA) | Checks WAV recordings for clipping, hum, and other quality problems; proposes approved repairs and keeps the original audio intact. |
| [LLM-Guided System Identification](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-ssariedd) | Samir Sarieddine | [Watch](https://youtu.be/7eUkWKG8Hyo) | Uses observed motion to propose and fit mechanical equations, then tests those models in a simulated controller. |
| [PaperBrief](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-shialexhe) | Shi He | [Watch](https://youtu.be/x6_4QMb3OYU) | Uses paper-reading AI workers to compare models across research papers, verify reported numbers, and export a report after approval. |
| [LifeOS Agent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-bxgldh) | Zhenglong Liu | [Watch](https://youtu.be/HaA32eAxROE) | Answers questions across a personal archive of tasks, journals, spending, and places; asks permission before adding or updating records. |
| [RunMedic](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-mousumidas625) | Mousumi Das | [Watch](https://youtu.be/NOO5xYpjjJE) | Diagnoses failed ML training runs from logs, configurations, and a troubleshooting guide, then proposes an approved relaunch in a simulated lab. |
| [Single-Cell Dataset Recommendation Agent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-sting12580) | Xin Wei | [Watch](https://youtu.be/5p0HIIgpLG4) | Searches CELLxGENE metadata for datasets matching a researcher's requirements, showing the supporting fields and any requirements it cannot verify. |
| [Mismatchmaker](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-djmodi-cell) | Devanshu Jayesh Modi | [Watch](https://youtu.be/cVy1WN8GLLc) | Explains why two transaction CSV reports disagree, using Python calculations to identify missing records, duplicates, formatting differences, and amount mismatches. |
| [FIFO Verification Agent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-prathamesh-hirekodi) | Prathamesh Giriraj Hirekodi | [Watch](https://youtu.be/DG8F3_K3Icc) | Writes FIFO test sequences, runs a hardware simulator, investigates failures, and drafts reproducible bug tickets for approval. |
| [Stimulation Protocol Advisor](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-omid-sh) | Omid Sharafi | [Watch](https://youtu.be/Um1oQuTGGlA) | Answers research questions from saved rat-eye stimulation simulations, citing calculated values and requesting approval before queuing missing simulations. |
| [Race Strategy and Weather Pacer](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-cizhou) | Cindy Zhou | [Watch](https://youtu.be/zWvWNd_8y8s) | Turns a runner's GPX route and finish-time goal into a pacing plan that accounts for elevation, weather, and terrain. |
| [Precedent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-dxj1031) | Xiaojie Deng | [Watch](https://youtu.be/BiU5xRl7qM8) | Helps a researcher clarify an idea, confirm its scope, and compare relevant papers with quoted evidence and explicit unknowns. |
| [LitReview](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-akmanjun-usc) | Abhishek Kyathasandra Manjunath | [Watch](https://youtu.be/GQEebVKAIpg) | Searches arXiv and OpenAlex, screens papers, and produces an annotated bibliography with page-level evidence for wireless and networking questions. |
| [LabMate](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-yanjx322002) | Jiaxuan Yan | [Watch](https://youtu.be/SCjeJKify20) | Checks lab-equipment availability, training, and booking policies, then reserves an instrument in a simulated database after approval. |
| [RTL Debug Agent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-omprajapati2110) | Om Suresh Prajapati | [Watch](https://youtu.be/n9J0HkM833M) | Investigates a failing Verilog test, proposes a patch for approval, and reruns simulation to check the repair. |
| [Preference-Aware Shopping Agent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-ycccccccccccc) | Yu-Chieh Huang | [Watch](https://youtu.be/TrUYscXqzXs) | Recommends gifts using preferences, calendar events, and relevant emails; asks permission before sending messages, creating reminders, or changing preferences. |
| [Evidence-Grounded Research Assistant](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-haiyangliee) | Haiyang Li | [Watch](https://youtu.be/OiUDN6QGbM8) | Writes research briefs from saved source passages, separating quotations from deductions that are checked by code. |
| [Evidence Brief](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-victor71643) | Chenlin Dai | [Watch](https://youtu.be/q0oC-TIuuw8) | Answers questions about seven AI-agent papers using a fixed collection of source-linked notes, showing supporting passages and gaps. |
| [Job Radar](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-dongyansun) | Dongyan (Jack) Sun | [Watch](https://youtu.be/EkxUA1GVDcc) | Uses résumé evidence to search for jobs, inspect matches, and refine the next search; saved jobs personalize later searches. |
| [Split-Ticket Flight Agent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-jwcho0609) | Jeongwoo Cho | [Watch](https://youtu.be/5EvruwzOhaM) | Finds cheaper separately booked flight legs in a simulated catalog, checks connection constraints, and books only after approval. |
| [AXA](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-danjilani) | Daniel Jilani | [Watch](https://youtu.be/j3j8aKlg9rg) | Turns a research paper into a cited draft X thread that the researcher can review, revise, and approve. |
| [CoursePlan](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-lenduong) | Le Duong | [Watch](https://youtu.be/l858y-aoLvM) | Builds a multi-semester USC CECS degree plan, checking credits, prerequisites, corequisites, and semester unit limits against the student's profile. |
| [Roamnote](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-huifeixinchen) | Huifeixin Chen | [Watch](https://youtu.be/5jy0LAzzetM) | Builds a day-by-day travel itinerary, checks travel time, overnight stays, and costs, and flags details that still need confirmation. |
| [RepoMedic](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-zhuoshen1111) | Zhuoshen Cheng | [Watch](https://youtu.be/0nXT7maK8ck) | Investigates a small Python project in a separate working copy, proposes a minimal patch, and verifies the repair after approval. |
| [RTL Verification Agent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-shishir-sk95) | Shishir Suresh Kumar | [Watch](https://youtu.be/9kJthk-Ummo) | Generates FIFO testbenches, runs SystemVerilog simulation, and checks the resulting trace against an independent Python reference model. |
| [CodeFix](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-vineetha00) | Vineetha Vallish Kumar | [Watch](https://youtu.be/u1M9JAFAwYY) | Investigates a Python bug, proposes a small diff, and tests the repair, with human approval before edits are applied. |
| [swebot](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-melmckune) | Melanie McKune | [Watch](https://youtu.be/CclJJONAuBY) | Investigates Python bug reports, edits code, and runs tests; asks permission before posting a patch or comment to a simulated issue tracker. |
| [PatchBench](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-alicia-xd-ma) | Alicia Ma | [Watch](https://youtu.be/MuOIY3s0Y2U) | Proposes and tests fixes for bundled Python exercises, then shows a diff for a teaching assistant to review and apply. |
| [Python Coding Assistant](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-wenjiepaaan) | Wenjie (Patrick) Pan | [Watch](https://youtu.be/oTLrvXbqHJg) | Reproduces one Python bug, tests a minimal repair in a copied workspace, and asks permission before applying the verified change. |
| [Travel Expense Claim Assistant](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-harrison12241) | Junhao Zhang | [Watch](https://youtu.be/Iova5B84q1w) | Turns travel receipts into a policy-checked reimbursement claim and submits it to a simulated expense system after the traveler approves. |
| [RentalDesk](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-c2c0c2c5) | Qinyan Zeng | [Watch](https://youtu.be/uuFQFF93G5g) | Compares rental cars by their full price, checks availability, and records the exact approved quote as a simulated reservation. |
| [Task-Management Agent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-pnfwr) | Yonghe (Yoland) Lyu | [Watch](https://youtu.be/vu9p0WIpL-Q) | Manages tasks and daily logs in local Markdown files through natural-language requests, with a command-line interface and optional Discord access. |
| [STANVERSE](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-yiqiaoba-beep) | Yiqiao Bai | [Watch](https://youtu.be/fVdxK9EJmqA) | Answers questions about fictional K-pop events, ticket rules, and magazine benefits with source links and an approved simulated subscription. |
| [Python/Jupyter Lab Assistant](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-ahhanagupta) | Ahhana Gupta | [Watch: Problem-to-Plan](https://youtu.be/dkoZrnIrpCo) | Diagnoses Python and Jupyter setup problems from documentation and environment reports. The presentation covers Problem-to-Plan, a software-engineering planning assistant. |
| [Horse Race Assistant](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-jasonfromspring) | Jason Phan | [Watch](https://youtu.be/953u1y4PfNU) | Helps horse-racing newcomers discover horses, pedigrees, and races from structured records, explaining how recommendations match their interests. |
| [DeskPilot](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-adhirajhangal) | Adhiraj Hangal | [Watch](https://youtu.be/cisotfg2yJg) | Resolves fictional bike-shop support tickets by checking orders and policies, then proposing refunds, booking changes, and replies for staff approval. |
| [TrojanBot Advisor](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-yuhe-yang) | Yuhe Yang | [Watch](https://youtu.be/j2Vc7XmHepA) | Checks course availability, eligibility, and scheduling rules, then updates a simulated registrar only after the student approves the enrollment. |
| [Date Planner](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-ryan-muraliraj) | Ryan Muraliraj | [Watch](https://youtu.be/q-NzVQokomc) | Plans a romantic outing from a simulated venue catalog, accounting for travel time, budget, and preferences before asking approval to save. |
| [IT Help Desk Assistant](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-akansha1jaiswal) | Akansha Jaiswal | [Watch](https://youtu.be/PC_6QqQ0ing) | Reads fictional IT tickets, retrieves relevant policy, asks for missing details, and updates the local ticket after approval. |
| [Retail Customer-Service Agent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-anushkakatiyar) | Anushka Katiyar | [Watch](https://youtu.be/DkvfLZzLfpY) | Handles simulated retail returns, exchanges, cancellations, and order changes, with human approval before changing stored records. |
| [VLSI Evidence Research Assistant](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-chalukyab) | Kota Chalukya Bhat | [Watch](https://youtu.be/NqvpnO6cg08) | Answers VLSI research questions from a fictional paper collection, attaching checkable quotations and asking permission before saving a brief. |
| [Research Brief Agent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-renzhil) | Renzhi Li | [Watch](https://youtu.be/u2xD4CxGRiU) | Clarifies a research question and ranks papers by relevance; the current implementation focuses on research scope, search, and screening. |
| [LA Day Planner](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-fengmaox-commits) | Fengmao Xie | [Watch](https://youtu.be/FA4LWqs-rEo) | Plans a day in Los Angeles, validates opening hours, travel times, and costs, and requests approval before each sandbox ticket booking. |
| [Multi-day Trip Planner](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-shunping-usc) | Shunping Li | [Watch](https://youtu.be/RXmcGRwe_Zc) | Builds a two-to-five-day Los Angeles itinerary, checks opening hours and costs, then saves the plan with the traveler's approval. |
| [Course Registration Assistant](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-jwong5-code) | Joshua Wong | [Watch](https://youtu.be/cqapZxYdUkw) | Finds course sections matching a student's request, proposes a selection, and enrolls through a simulated registrar after approval. |
| [DayTrip](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-jiwen37) | Jiwen Li | [Watch](https://youtu.be/gXP2cO0Ebrs) | Plans a one-day visit to fictional Harbor City, checks the schedule, and saves the itinerary only after explicit user approval. |
| [Customer Support Ticket Agent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-alexiosnet) | Alexios Rustom | — | Helps support staff resolve fictional order issues using verified policies, with approval before refunds, replies, or ticket changes. |
| [Reliable Agent Runtime](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-jerry-wy-usc) | Jerry Wu | [Watch](https://youtu.be/UAeSfYvtObQ) | Extracts and verifies five fields from a synthetic invoice, then asks an accounts-payable reviewer for approval before saving to SQLite. |
| [Viterbi T-Shirt Complaint Assistant](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-guagua174) | Yanzhe Li | [Watch](https://youtu.be/NVnkixQ7QOA) | Checks fictional shirt orders, clarifies missing or incorrect items, and saves the exact complaint only after the customer approves. |
| [What Does a Benchmark Actually Test?](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-mrshinigamida) | Rama Bhogasamudram | [Watch](https://youtu.be/Cxu5RSwuZho) | Project presentation; the linked repository currently contains the assignment instructions and video link. Implementation details are not yet available there. |
| [Project repository (details pending)](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-eric0312) | @eric0312 | — | Project title, description, and presentation link were not available in the repository when this list was compiled. |
| [Research Brief Agent](https://github.com/usc-agentic/ee599-designing-and-building-autonomous-ee599-agentic-applic-renzhil) | Renzhi Li | [Watch](https://youtu.be/T2Ir5kFQO1w) | Creates specialist AI workers to investigate brain-signal models, run bounded ML experiments, and propose changes for review. |
## Source and updates

This repository contains the published lecture PDFs and this README. Editable PowerPoint files, lecture authoring scripts, assignment solutions, and instructor notes are maintained privately. Student starter code is available through the assignment links above.

PDFs are exported from the current teaching documents and copied here through an explicit publication list. Updates originate in the private authoring repository. Please report broken links or material errors through this repository's issues.
