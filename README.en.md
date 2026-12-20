[Português](README.md) | [English](README.en.md)

<div align="center">

# 🎓 Gestor Empreendedor

### E-learning platform for training public managers

![Screenshot of the system](print.png)


**Video courses, learning paths, surveys, support and verifiable certificates, all in one place.**

<br>

[![Try it now](https://img.shields.io/badge/▶_TRY_IT_NOW-6d28d9?style=for-the-badge&logo=github&logoColor=white)](https://nathycarvalhodev.github.io/gestor-empreendedor/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nathália_Carvalho-2563eb?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nathalia-carvalho-de-albuquerque/)

<br>

![React](https://img.shields.io/badge/React-1e3a8a?style=flat-square&logo=react&logoColor=61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-1d4ed8?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5b21b6?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0369a1?style=flat-square&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4c1d95?style=flat-square&logo=postgresql&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-2563eb?style=flat-square)

<br>

| 📄 44 pages | 👥 3 access profiles | 🎥 Video lessons | 🏅 Verifiable certificate |
| :---: | :---: | :---: | :---: |
| public area, student, operator and admin | student, operator and administrator | progress tracked lesson by lesson | public verification by code |

</div>

---

## 📖 Table of contents

- [What this project is](#-what-this-project-is)
- [Screen gallery](#-screen-gallery)
- [Who it was made for](#-who-it-was-made-for)
- [The problem it solves](#-the-problem-it-solves)
- [Map of the areas by profile](#-map-of-the-areas-by-profile)
- [Detailed features](#-detailed-features-by-area)
- [Step-by-step flows](#-step-by-step-flows)
- [Results and impact](#-results-and-impact)
- [Stack used](#-stack-used)
- [Architecture in a simple way](#-architecture-in-a-simple-way)
- [My role in the project](#-my-role-in-the-project)
- [How to test](#-how-to-test)
- [Honest notes](#-honest-notes)
- [About me](#-about-me)

---

## 💡 What this project is

Gestor Empreendedor is a distance learning platform, a complete e-learning system, created to train public managers. Think of it as an entire online school: it has the public page with the courses, the student's classroom, the front office that assists people and keeps things organized, and the management that runs everything.

In practice, the platform brings together:

- 📚 **Course catalog** organized by categories, with a details page for each course
- 🎥 **Video lessons** with tracking of what the student has already watched
- 📈 **Progress and attendance** recorded for the student and the team to follow
- 📝 **Surveys** for evaluation and satisfaction, applied to students
- 🏅 **Digital certificates** with a public verification code
- 💬 **Ticket support** with conversation, attachments and status tracking
- 🛠️ **Admin panel** for courses, modules, users, reports and settings
- 🔎 **Audit trail** of administrative actions, to know who did what

I built and evolved this platform as a fullstack developer, and this README is its manual. Here I explain each area calmly, the way I would like to read it if I were seeing the system for the first time.

## 🖼️ Screen gallery

A visual tour of the platform, in the order in which a person usually gets to know the system: first the public page, then the management view, the course from the inside and, finally, the lesson. All the screens below were captured from the public demo, with sample data created only to show how it works.

### 1. Public home page

![Public home page of Gestor Empreendedor](home.png)

*Caption: the program's front door. The home page presents the training proposal for leading entrepreneurship in the municipalities of Rio de Janeiro state, with shortcuts to courses and categories and a direct button to the dashboard. Right below, the cards sum up the platform's promise: quality content, active participation, follow-up and community.*

### 2. Administration panel

![Administration panel of Gestor Empreendedor](print.png)

*Caption: the management office. The admin panel shows the platform overview in cards, with students, courses, submitted activities and items awaiting review, as well as quick actions and recent activity. In the side menu are courses, users, tickets, certificates, surveys, reports, certificate template, audit trail and analytics dashboards. The numbers in the image are from the demo, not from a real class.*

### 3. Course page

![Course page in the student area](curso.png)

*Caption: the course from the inside. The page shows the cover, the number of lessons and the overall progress bar, so the student knows at a glance how far they have come and how much is left. Below, each module lists its lessons with a status badge, such as submitted, and the button to review or continue.*

### 4. Lesson page

![Lesson page with support materials and side path](aula.png)

*Caption: the classroom itself. In the center are the title, the description, the approved activity notice and the support materials to download. On the side, the module path shows the lessons in order, with a completed mark on the ones already done, so the student never gets lost along the way.*

## 👥 Who it was made for

| Profile | Who they are | What this person does on the platform |
| --- | --- | --- |
| 🎓 **Student** | Public manager in training | Watches the lessons, follows their progress, answers surveys, requests a certificate and opens a support ticket |
| 🧑‍💼 **Operator** | Support and front office team | Handles tickets, reviews certificate requests, follows students and generates reports |
| 👑 **Administrator** | Program management | Creates courses and modules, manages users and surveys, views dashboards, configures the system and checks the audit trail |
| 🌐 **Visitor** | Anyone, without login | Discovers the courses in the public area and verifies the authenticity of a certificate |

Each profile only sees what makes sense for them. The student does not see the admin panel, the operator does not change system settings, and the visitor does not access the logged-in area. This is guaranteed by routes protected by profile: if someone tries to enter an area that is not theirs, the platform blocks it and shows the unauthorized access screen.

## 🎯 The problem it solves

Public training programs tend to grow fast and, along with the growth, comes the mess: a spreadsheet to control attendance, email to send certificates, loose messages to answer questions, and nobody knows for sure who completed what.

The problems I saw up close and that the platform tackles are these:

1. **Too much manual tracking.** Without a system, knowing each student's progress becomes painstaking spreadsheet work.
2. **Certificate without proof.** A loose PDF proves nothing. Whoever receives it needs a simple way to check whether that certificate is real.
3. **Scattered support.** Student questions across several channels get lost, have no history and have no owner.
4. **Disconnected surveys.** Evaluating satisfaction and learning outside the platform makes it hard to cross the answers with the courses.
5. **Management without visibility.** Without reports and dashboards, the coordination decides in the dark.

Gestor Empreendedor's answer is to bring everything into a single flow: the student studies, the system records, the team follows, the certificate comes out verifiable and management sees the numbers.

## 🗺️ Map of the areas by profile

The platform has 44 pages divided into four large areas. This is the complete map:

### 🌐 Public area, no login

| Screen | What it is for |
| --- | --- |
| Home page | Presents the program, the featured courses and invites people to sign up |
| Courses | Complete catalog of available courses |
| Categories | Courses grouped by topic, to quickly find what interests you |
| Course details | Description, modules and lessons of a specific course |
| Watch | Video playback page |
| Verify certificate | Public check of a certificate's authenticity by code |
| Login | Entry for those who already have an account |
| Sign up | Creation of a new student account |
| Password recovery | Password reset by email |
| Unauthorized access | Notice when the profile cannot enter that area |
| Page not found | Friendly screen for an address that does not exist |

### 🎓 Student area

| Screen | What it is for |
| --- | --- |
| Home | Student summary, highlighting the last course watched and shortcuts |
| My courses | Courses the student is enrolled in or can start |
| Course details | Modules and lessons of the course, with what has already been completed |
| Lesson | Lesson video player, comments and activity submission |
| Progress | Completion percentage and progress history |
| Attendance | Attendance record for lessons and meetings |
| Surveys | Surveys available to answer |
| Certificates | Certificates earned and requests for new ones |
| My activities | Files and activities the student has submitted |
| Support | Opening and tracking of help tickets |
| Profile | Student's editable personal data |

### 🧑‍💼 Operator area

| Screen | What it is for |
| --- | --- |
| Home | Overview of the day's work, with pending items highlighted |
| Tickets | Queue of student support requests |
| Certificates | Review of certificate requests |
| Students | Student list and follow-up |
| Student uploads | Activities and files submitted by students |
| Reports | Operational reports ready to consult |
| Generate report | Building a custom report, with filters |

### 👑 Administrator area

| Screen | What it is for |
| --- | --- |
| Home | Platform overview |
| Courses | Creation and editing of courses |
| Course modules | Organization of modules and lessons, with drag and drop to reorder |
| Users | Management of accounts and access profiles |
| Surveys | Creation and follow-up of surveys |
| Edit survey | Building the questions of a survey |
| Certificates | Certificate requests awaiting review |
| Certificate template | Configuration of the look of the issued certificate |
| Tickets | All support requests |
| Ticket details | Full conversation of a support request |
| Dashboards | Platform charts and indicators |
| Student activities | What students submitted and did |
| Student report | Consolidated view of student performance |
| Audit trail | Record of administrative actions |
| Settings | General system adjustments |
| Generate report | Custom reports with export |

## ✨ Detailed features by area

### 📚 Courses and lessons

- Catalog with search and categories, with course cards and a featured carousel on the home page
- Course divided into **modules**, and each module divided into **lessons**, like a path
- Video player with a record of what was watched, so the student can resume where they left off
- "Continue watching" card on the student's home, pointing to the last course accessed
- Lesson support materials available to download
- Comments on the lesson, so the student can ask questions in the right context
- Activity submission by the student right on the lesson page, with a dedicated area to review submissions
- Video information, such as duration, fetched automatically by the video integration

### 📈 Progress, attendance and follow-up

- Completion percentage calculated from the lessons watched
- Progress screen for the student to see how much is left
- Attendance record for lessons and meetings
- For the team, a student list with individual follow-up and a student folder with their history
- Consolidated student report for the coordination

### 🏅 Verifiable certificates

- The student requests the certificate when finishing the course, through the Certificates screen
- The request lands in the team's queue, in the operator's and administrator's Certificates area
- The team reviews and approves, and the certificate is generated as a PDF with the student's and the course's data
- Each certificate carries a **verification code**
- Anyone can check the certificate on the public verification page, without needing to log in
- The administrator configures the certificate's visual template on a dedicated screen

This design solves the classic fake certificate problem: the paper may even be copied, but the code only validates if the certificate really exists in the system.

### 📝 Surveys

- The administrator creates surveys and builds the questions in a dedicated editor
- The student answers through the Surveys screen in their area
- The answers are linked to the student and to the course, which makes reading the results easier
- It serves for satisfaction, learning and program quality evaluation

### 💬 Ticket support

- The student opens a ticket through the Support screen, describing the problem
- The conversation happens inside the ticket itself, with full history
- Files can be attached to messages, from both sides
- Each ticket has a visible status, so the student knows whether it is waiting, being handled or resolved
- The operator and the administrator see the queue with filters and service metrics
- Read and sent indicators on messages, like in a chat app

### 👑 Administration

- Creation and editing of courses, modules and lessons, with **drag and drop** to reorder lessons
- User management, with data editing, profile changes and password reset
- Dashboards with platform usage charts
- Reports with PDF and spreadsheet export
- General system settings on a single screen
- **Audit trail**: a record of who performed each administrative action, important in a public system

### ♿ Experience and accessibility

- Light and dark theme, with a toggle button at the top
- Guided tour to introduce the platform to first-time visitors
- Notification center inside the platform
- Player with accessibility features
- CPF validation at sign-up, to avoid wrong data right at the door
- Responsive layout, designed to work well on mobile, which is where many people study
- Friendly error screen and its own not-found page, without leaving the user lost

## 🔄 Step-by-step flows

### 1️⃣ The student takes the course through to the certificate

1. The student signs up on the public sign-up page and logs in
2. They enter the student area and choose a course in My courses or through the catalog
3. On the course page, they see the modules and lessons in order
4. They open the first lesson, watch the video and download the support material, if there is any
5. If they have a question, they comment on the lesson itself or open a support ticket
6. If the lesson asks for an activity, they submit the file right there
7. With each completed lesson, their progress rises on the Progress screen
8. Along the way, they answer the surveys that appear on the Surveys screen
9. When finishing the course, they go to Certificates and request the certificate
10. The team reviews the request and, once approved, the certificate becomes available to download as a PDF

### 2️⃣ Anyone verifies a certificate

1. The person receives a certificate, for example in a selection process
2. They access the public **Verify certificate** page, without needing an account
3. They type the code printed on the certificate
4. The platform queries the database and answers right away
5. If the code exists, they see the official data: student, course and issue date
6. If the code does not exist, the platform warns that it did not find a valid certificate

### 3️⃣ The administrator creates a new course

1. The administrator enters the administrative area and opens the Courses screen
2. They create the course with name, description, category and cover
3. They open the modules screen for that course
4. They create the modules in the order of the learning path
5. Inside each module, they register the lessons with the videos and materials
6. If the order needs to change, they drag the lessons to the new position
7. With everything ready, the course starts appearing in the catalog for students

### 4️⃣ The operator handles a support ticket

1. The student opens a ticket on the Support screen explaining the problem
2. The ticket enters the queue on the operator's Tickets screen, with waiting status
3. The operator filters the queue, opens the ticket and reads the conversation history
4. They reply inside the ticket itself and can attach a file, if it helps
5. The student receives the reply and continues the conversation in the same place
6. When the problem is solved, the operator closes the ticket
7. The service metrics are updated for the coordination to follow

## 🌱 Results and impact

Without inventing a pretty number: I do not claim a number of trained students, a completion percentage or savings generated, because those data belong to the program and I have no way to prove each one here. The impact I can describe honestly is what the platform changes in the practice of those who train and those who learn.

### Training public managers on its own platform

The program gains a home of its own on the internet, instead of depending on generic tools and scattered files. Public managers find the courses organized by category and by path, watch the video lessons at their own pace, download the support materials and submit activities in the same place where they study. For those who coordinate, courses, modules and lessons are created and reordered in a single panel, without needing technical knowledge to set up a new class or update content.

### Verifiable certificate building trust

The certificate stops being just a pretty file and starts carrying a code that anyone can check on the public verification page, without login and without needing to call the front office. This builds trust on both sides: the manager who completed the course presents a document that proves itself, and whoever receives that certificate, such as a public body or a selection process, confirms its authenticity in seconds. The team's review before issuing closes the cycle, because the certificate only comes into existence after the completion is checked.

### Progress tracked, without a parallel spreadsheet

Each lesson watched, activity submitted and attendance recorded feeds the student's progress automatically. The student sees how much they have done and how much is left, which helps keep the pace through to the end of the path. The team follows students, activities and requests through dedicated screens, with reports and dashboards to see the whole operation. Ticket support and surveys inside the platform complete this follow-up, because questions, evaluation and learning are recorded in the same system, with history and an owner.

| Before, improvised | With the platform |
| --- | --- |
| Attendance and completion controlled in a spreadsheet | Progress and attendance recorded lesson by lesson, in the system itself |
| Certificate sent as a loose file, without proof | Certificate with a public verification code |
| Student questions scattered across several channels | Ticket support, with conversation, attachments and status |
| Evaluation survey outside the course | Surveys linked to the student and the course, inside the platform |
| Coordination deciding without a view of the whole | Dashboards, reports and audit trail of administrative actions |

Summing up with both feet on the ground: the platform's result is organizing the training end to end, from enrollment to the verifiable certificate, with each manager's progress followed by the student and by the team. It is this design, and not a made up number to impress, that I present as the project's impact.

## 🧰 Stack used

| Layer | Technology | What I used it for |
| --- | --- | --- |
| Interface | React with TypeScript | Reusable components and typed code, safer to evolve |
| Build and development | Vite | Fast development server and optimized build |
| Styling | Tailwind CSS | Consistent, responsive look that is quick to adjust |
| Components | Radix UI | Accessible dialogs, menus and forms ready to style |
| Navigation | React Router | Public routes and routes protected by access profile |
| Client data | TanStack Query | Cache, synchronization and loading states |
| Forms | React Hook Form with Zod | Clear field validation, from sign-up to surveys |
| Charts | Recharts | Dashboards and indicators in the administrative area |
| Drag and drop | dnd-kit | Reordering lessons in modules |
| Documents | jsPDF and spreadsheets | Certificate and reports in PDF, reports in spreadsheet |
| Database | PostgreSQL | Data on students, courses, progress, tickets and certificates |
| Data access | REST API | Communication between the interface and the database |
| Authentication | Login with email and password | Sign-up, entry, password recovery and profiles |
| Files | File storage | Lesson materials, activities and ticket attachments |
| Access rules | Row-level permissions in the database | Each profile only sees what it may see |
| Serverless functions | Functions on the server | Sensitive tasks outside the browser, such as issuing and verification |

## 🏗️ Architecture in a simple way

Without complicating things: the platform is a web application that runs in the browser and talks to a PostgreSQL database through a REST API. The browser takes care of the screen and the experience. The server takes care of the truth of the data and the rules of who can see what.

```mermaid
flowchart TD
    A["🌐 Visitor"] --> P["Public area<br/>courses and certificate verification"]
    B["🎓 Student"] --> AL["Student area<br/>lessons, progress, certificates, support"]
    C["🧑‍💼 Operator"] --> OP["Operator area<br/>tickets, certificates, reports"]
    D["👑 Administrator"] --> AD["Administrative area<br/>courses, users, dashboards, audit trail"]
    P --> API["REST API"]
    AL --> API
    OP --> API
    AD --> API
    API --> DB[("PostgreSQL<br/>students, courses, progress,<br/>tickets, certificates")]
    API --> FILES["File storage<br/>materials, activities, attachments"]
    API --> FN["Serverless functions<br/>issuing and verification"]
```

Some decisions I made that make a difference day to day:

- **Routes protected by profile.** The right screen for the right person, and friendly blocking for whoever tries to enter where they should not.
- **Permission also in the database.** Hiding the button on the screen is not enough. The access rule holds at the source of the data.
- **Reused components.** Course card, ticket status badge, filters and dialogs appear on several screens from a single codebase.
- **Well cared-for states.** Loading, error and empty list each have their own treatment, so the screen never goes silent in front of the user.
- **Audit trail from early on.** In a system linked to a public program, knowing who changed what is not a luxury, it is a necessity.

## 🙋 My role in the project

I am Nathália Carvalho, a software engineer and junior fullstack developer and also a Biology teacher. I worked at Territorialize from August 2025 to May 2026, where I led the junior automation and AI team, and it was in that context that I built and evolved Gestor Empreendedor.

My work on the project included:

- Building and evolving the screens of the four areas: public, student, operator and administrator
- Modeling the flow of courses, modules, lessons, progress and attendance
- Complete certificate flow, from the student's request to public verification
- Ticket support with conversation, attachments, filters and metrics
- Surveys, from the question editor to the student's answer
- Reports and dashboards for the coordination to see the operation
- Organizing the junior team's deliveries, dividing tasks and reviewing what went in

Being a teacher helped me a lot here. I think about the screen the way I think about a lesson: the person needs to understand where they are, what the next step is and how to know they have finished. Much of the platform's experience choices were born from that educator mindset.

## ▶️ How to test

The platform is live for you to explore:

### 👉 [nathycarvalhodev.github.io/gestor-empreendedor](https://nathycarvalhodev.github.io/gestor-empreendedor/)

A quick tour itinerary:

1. **Start on the home page** and notice the featured courses and the categories
2. **Open the course catalog** and enter a course's details to see modules and lessons
3. **Visit the certificate verification page** to understand how the public check works
4. **Explore the logged-in areas** with the sample data already loaded
5. **Stop by the Certificates screen** and see how the requests work
6. **Stop by the Tickets screen** and see the support queue, the filters and the statuses
7. **Switch the theme** between light and dark with the button at the top and test on mobile too

> 💡 **About the data:** the published version uses **sample data**, created only for demonstration. Names, courses, certificate requests and tickets you see there are fictional and serve to show how the screens really work without exposing anyone's data.

## 📝 Honest notes

I prefer to be transparent about what this repository shows and what it does not show:

- **The complete code is private.** This repository presents the project and the public demo. I can show the architecture and selected excerpts in an interview, calmly and with context.
- **The demo uses sample data.** It serves to navigate and understand the flows. It is not the program's real operating environment.
- **Not everything that exists in production appears in the demo.** Real integrations and data stay out of the public version, for security and privacy.
- **I will not invent a pretty number.** I do not claim a number of students, savings generated or a result I cannot prove. What I claim is what is here: the screens, the flows and the decisions I made.
- **It is a living project in my trajectory.** It represents my real level today: a software engineer and junior fullstack developer, with practical experience in automation, AI and educational products, learning and evolving with each delivery.

## 👩‍💻 About me

I am **Nathália Carvalho de Albuquerque**, a fullstack developer focused on automation, AI and education products. I am also a Biology teacher, graduated from UERJ, and I believe good technology is the kind an ordinary person can use without a manual. Ironically, this README is a manual. But that is because I like explaining things well.

- 💼 LinkedIn: [linkedin.com/in/nathalia-carvalho-de-albuquerque](https://www.linkedin.com/in/nathalia-carvalho-de-albuquerque/)
- 🐙 GitHub: [github.com/nathycarvalhodev](https://github.com/nathycarvalhodev)
- 📧 Email: nathycarvalhoflu@gmail.com

<div align="center">

---

**Gestor Empreendedor** · E-learning platform for public managers

Made with React, TypeScript and a lot of care for those who teach and those who learn. 💙💜

</div>
