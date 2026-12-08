# Project Scope Statement: Kimberly Aldana’s Personal Portfolio

- **Project Manager:** Kimberly Aldana
- **Course:** CMPA 3301 — Fundamentals of Computing Applications
- **Project:** Project 03 — A Full Project Proposal
- **Status:** Reviewed scope for Project 03

## Project Purpose

Create a professional, two-page personal portfolio that introduces my background in sales management and employee training, my studies in Human-Centered Artificial Intelligence at Texas Tech University, and my interests in people-centered technology, privacy, and consent.

The project will expand my existing personal introduction website into a cohesive public portfolio. It will also demonstrate my ability to define scope, plan tasks, assess risks, respond to feedback, and document lessons learned while developing and publishing a website.

## Target Audience

The primary audience is my CMPA 3301 instructor and classmates, who will evaluate the website and its supporting project management documentation.

The secondary audience includes prospective employers and professional contacts seeking an introduction to my experience, education, and career interests. Visitors should be able to understand my background and navigate the website without technical knowledge or a GitHub account.

## Project Description

Develop a static website with two connected pages, one shared external stylesheet, and supporting Markdown documentation. The website will build on the HTML and CSS skills demonstrated in Projects 01 and 02.

The homepage will provide a concise introduction and direct visitors to a more detailed About page. The About page will explain how my experience working with customers and training employees connects to my education and professional direction.

Both pages will use semantic HTML, consistent navigation, and the existing blush-and-berry color palette. Styling will remain in the external stylesheet. The layout will accommodate narrow and wide screens without clipping text or requiring horizontal scrolling at the tested screen widths.

All final deliverables will be maintained in one public GitHub repository. GitHub Pages will host the website, and the repository README will connect the technical files with the planning documents.

## Deliverables

### 1. Homepage — index.html

The homepage will include:

- A descriptive browser title and one main heading identifying Kimberly Aldana.
- A brief introduction mentioning my Human-Centered AI studies.
- A concise statement of my professional interests.
- Clearly labeled navigation links to Home and About.
- A descriptive link to my GitHub profile.
- Semantic elements, including header, navigation, main content, and footer.

### 2. About Page — about.html

The About page will include:

- A descriptive browser title and one main heading identifying the page.
- A section describing my sales management and employee training background.
- A section describing my education and Human-Centered AI studies.
- A section explaining my career interests in people-centered technology, privacy, and consent.
- A short list of personal interests.
- The same Home and About navigation used on the homepage.
- Semantic structure consistent with the homepage.

The About page will provide additional detail rather than repeat the homepage introduction.

### 3. Shared Stylesheet — style.css

One external stylesheet will style both HTML pages and include:

- The established blush background, berry headings, and dark plum text.
- Consistent typography, spacing, and content widths.
- Readable paragraph line spacing.
- Styling for navigation links, including visible keyboard focus.
- A flexible layout that allows content and navigation to wrap on narrow screens.

Neither HTML file will contain inline styling or an embedded style block.

### 4. Repository Guide — README.md

The README will include:

- A clear project title.
- A description of the website’s purpose and intended audience.
- A clickable link to the live website.
- A relative link to the docs/ folder.
- An overview of the website files and project documents.
- Instructions for viewing the website locally.
- A brief list of the tools used to develop and publish the project.

### 5. Revised Scope — docs/scope.md

This document will contain the scope statement from Assignment 03, revised after considering Assignment 04 peer feedback.

Applicable feedback will be incorporated into the scope. Any recommendations that are deferred will be identified with a brief explanation. The final scope will describe the work actually authorized for completion.

### 6. Project Plan — docs/plan.md

The project plan will include:

- A Work Breakdown Structure dividing the project into planning, content development, website development, testing, documentation, and publication.
- A task schedule identifying task order, dependencies, target completion dates, and responsibility.
- Risk analysis covering issues such as file confusion, broken links, styling problems, and limited development time.
- Impact and probability ratings for each identified risk.
- A named TAME response—Transfer, Accept, Mitigate, or Eliminate—and a specific action for each risk.
- Brief progress checkpoints to compare completed work with the schedule and identify necessary adjustments.

### 7. Project Retrospective — docs/retrospective.md

After completing and testing the project, write a reflection addressing:

- What went well.
- What went wrong or presented difficulties.
- What I would do differently in a future project.

The reflection will use specific examples from this project and identify practical improvements. It will be written after the work so that it reflects actual experience.

## Required Repository Organization

The final repository will contain these seven required deliverables:

- README.md
- index.html
- about.html
- style.css
- docs/scope.md
- docs/plan.md
- docs/retrospective.md

The three project management documents will be stored inside docs/. The HTML files, stylesheet, and README will remain in the repository root.

The Assignment 03 submission will be named final-project-scope.md. Its revised content will become docs/scope.md for the final project.

## Desired Results and Acceptance Criteria

The project will be considered complete when:

1. A single public GitHub repository contains all seven required deliverables in the specified locations.
2. The README links successfully to both the live website and the docs/ folder.
3. Both website pages load publicly through GitHub Pages without requiring visitors to sign in.
4. Home and About navigation works from both pages using relative file paths.
5. Both HTML pages load the same style.css file and display consistent colors, typography, and spacing.
6. Each page has a descriptive title, one main heading, logically ordered section headings, and semantic page structure.
7. All internal links and the GitHub profile link open their intended destinations.
8. Content remains readable without overlapping or horizontal scrolling at browser widths of approximately 375 pixels and 1280 pixels.
9. Keyboard users can reach and activate navigation links and identify the focused link.
10. HTML validation identifies no remaining errors, and the stylesheet contains no known syntax errors.
11. The scope reflects consideration of peer feedback, the plan includes a WBS and TAME risk analysis, and the retrospective answers all three required questions with project-specific examples.
12. Meaningful development stages are recorded through descriptive Git commits, and all final changes are pushed to GitHub.
13. The submitted Project 03 repository link opens the completed public repository.

## Exclusions

This project will not include:

- More than two website pages.
- JavaScript, interactive applications, or a chatbot.
- Contact forms, user accounts, databases, or collection of visitor information.
- Online purchases, payment processing, or other e-commerce functions.
- An embedded Google Map; the separate Mini Change Request exercise evaluates that feature without requiring implementation.
- Third-party analytics or tracking tools.
- Custom domains, paid hosting, or purchased design assets.
- A blog, downloadable résumé, or separate project gallery.
- Original photography, video production, or complex animations.
- Ongoing maintenance after the course project is submitted.

These boundaries keep the project achievable while allowing sufficient time for documentation, peer feedback, and testing.

## Constraints

### Time

Complete the initial scope by the Assignment 03 deadline of November 29, 2026. Incorporate peer feedback during Week 07 and complete the full project by the Project 03 deadline listed in Canvas.

Development will use manageable work sessions, with separate time reserved for testing, documentation, and final submission. Optional improvements will be deferred if they threaten required deliverables.

### Quality

The final website must meet the two-page requirement, use one shared external stylesheet, and function publicly through GitHub Pages.

The project must demonstrate clear writing, consistent design, readable content, working navigation, basic keyboard usability, and complete project management documentation.

### Budget and Resources

The planned additional monetary budget is $0. Development will use my existing computer and freely available tools, including VS Code, GitHub Desktop, GitHub, and GitHub Pages.

My available development time is the primary limited resource.

## Assumptions

- My existing HTML and CSS files are available as a starting point.
- I retain access to my computer, internet connection, GitHub account, and course materials.
- GitHub Pages remains available for publishing the static website.
- Peer feedback will be available through Assignment 04; the schedule will allow time to evaluate and apply it.
- All published personal and professional information will be reviewed for accuracy and suitability for a public website.
- The final deadline and any additional submission instructions will be verified in Canvas.

## Roles and Responsibilities

I will serve as project manager, content author, developer, tester, and repository maintainer.

My instructor provides requirements and evaluation criteria. A classmate will provide peer review through Assignment 04. I remain responsible for evaluating feedback, making revisions, and verifying the final deliverables.

## Change Management

Proposed additions will be evaluated before implementation by documenting:

- The reason for the change.
- Its expected value to the intended audience.
- Its impact on time, quality, and budget.
- Whether it requires changing an existing deliverable or exclusion.

Changes affecting course requirements will be clarified with the instructor. Accepted changes will be recorded in the scope and task schedule, and relevant file changes will be committed with descriptive messages.

Features that do not sufficiently support the project purpose or fit the remaining schedule will be deferred.
## Peer Review and Scope Revision

Tracy Rodriguez reviewed this scope during Assignment 04. She found
the purpose and audience clear, the acceptance criteria measurable,
and the exclusions well defined. Her only suggested change was to
use final-project-scope.md as the Assignment 04 submission filename.

No content changes were requested. The agreed project boundaries
have been retained, and this final version is stored as docs/scope.md
to meet the Project 03 repository requirements.

The final project deadline is December 9, 2026, at 11:59 PM Central Time.