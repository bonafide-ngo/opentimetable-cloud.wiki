[Home](Home) / [Requirements](Requirements)

This document resumes the main requirements identified during the **Sprint 1 - Analysis Phase**.

## General `HP`
The project will operate as an interactive application, dynamically generating content from diverse data sources and providing a user-friendly, interactive interface. The layout will be designed to be flexible, utilizing responsive design principles and supporting customizable themes.

**Steward obs.**
- Client Framework: Bootstrap will be used for developing the client-side framework.
- API-Based Services: Web services will be implemented using standard APIs (JSON-RPC and REST).
- Ajax Interface: An interactive Ajax interface will be enabled to enhance user experience.

**Sponsor obs.**
- Custom Themes: A custom theme must be generated based on a provided style guide.

## Data `HP`
The application must be capable of reading from various types of data sources.

**Steward obs.**
- Universal Data Interface: A universal data interface is required to normalize non-standard data feeds and sources, ensuring compatibility and reliability. Provide standard support for [OTF - Open Timetable Format](https://github.com/bonafide-ngo/opentimetable-standard).

**Sponsor obs.**
- Risk Minimization: The system should enable the integration of timetables from non-standard data sources while minimizing the risks associated with unconventional data changes.

## Accessibility `HP`
The application must meet the accessibility standard [WCAG 2.1](https://www.w3.org/WAI/WCAG22/quickref/?versions=2.1) up to level **AA**.

## Multilingual User Interface `HP`
The application must support a multilingual user interface. The system will default to the browser's language setting, but users must be able to change and retain their preferred language.

**Steward obs.**
- Users will be able to retain their chosen language using an essential cookie.
- English will serve as the system's default and fallback language, as well as the basis for translation into additional languages.
- Ideally, the application should enable a multilingual data source aligned with the selected user interface.

**Sponsor obs.**
- Initially, the system will require support for English (en) and Irish (ga) `HP`. Further languages can be considered `LP`.
- Although providing a multilingual user interface is mandatory, the system must be flexible enough to accommodate a single neutral language for the data source (i.e., English only). For example, courses, venues, and departments may have a single name that remains consistent across the educational institute.

## Landing page `HP`
The application requires a comprehensive landing page containing links to key timetable resources:
- [Lectures](#Lectures)
- [Venues](#Venues)
- [Departments](#Departments)
- [Student](#Student)

**Steward obs.**
- The Student resource must integrate with an authentication mechanism, such as Single Sign-On (SSO).

**Sponsor obs.**
- Include additional institutional links to facilitate navigation and provide helpful information to the end-user.

## Lectures `HP`
The Lectures timetable allows a public user to search by most courses that are offered by the educational institute. The selection criteria is driven by a multi-step process in a hierarchical order:
- **Step 1** - Select Course
- **Step 2** - Select Period(s) (All / Semesters / Weeks)
- **Step 3** - Select Module(s)

## Venues `HP`
The Venues timetable allows a public user to search the timetable by venue. The selection criteria is driven by a multi-step process in a hierarchical order:
- **Step 1** - Select Venue(s)
- **Step 2** - Select Period(s) (All / Semesters / Weeks)

## Departments `HP`
The Departments timetable allows a public user to search the timetable by department. The selection criteria is driven by a multi-step process in a hierarchical order:
- **Step 1** - Select Department(s)
- **Step 2** - Select Course(s)
- **Step 3** - Select Period(s) (All / Semesters / Weeks)
- **Step 4** - Select Modules(s)

## Students `HP`
The Students timetable is a personalized timetable. The student is required to login using their SSO credentials. The selection criteria is driven by a single-step process:
- **Step 4** - Select Period(s) (All / Semesters / Weeks)

**Steward obs.** `LP`
- A future enhancement for the application is to expand its capabilities to support personalized entries. This could include recording tutorials, practicals, sports, and social activities, allowing students to have a comprehensive and customized timetable. By incorporating these rich features into the mobile app, Open Timetable Cloud would become the central calendar hub for students, seamlessly integrating their academic, extracurricular, and personal schedules. This enhancement would not only improve user experience but also foster better time management and organization for students, making it an indispensable tool in their daily lives.

**Sponsor obs.**
- If possiible the period should default to the current week of the year and auto-generate the relevant timetable.

## Timetable `HP`
The timetable will be displayed as a weekly calendar with hourly timeslots, optimized for both desktop and mobile devices.

**Steward obs.**
- A mobile-first approach (aka Compact View) is recommended due to the predominance of mobile traffic.
- A traditional wide table rendering, supporitng screen scrolling, will also be provided (aka Full Week) 

**Sponsor obs.**
- A Monday to Friday calendar with hourly slots is recommended.
- Timestamp: provide a clear timestamp evidence of when the output was generated.

## Share / Link `HP`
Implement a service to share public timetables via mobile and desktop. On mobile, use native sharing features (e.g., WhatsApp, Messenger); on desktops, provide shareable links.

## iFrame `MP`/ Embed `LP`
While embedding timetables in third-party sites is desirable, it must be balanced with security concerns. Embedding will be restricted to whitelisted domains belonging to the organization. Embedding requires a full integration with the hosting site, making this solution not widely suitable, especially in relation to legacy systems. Implementing an iFrame strategy requires the contraint of setting a whitelisted domain, allowing the integration only under the pre-approved domain.

**Steward obs.**
- iFrames are not recommended for third-party sites due to security and responsiveness issues. Using links is a simpler and more secure approach.

**Sponsor obs.**
- Evaluate integration with existing, especially legacy, systems carefully.
- Review prioritisation of iFrame and Embedding features with the steering group (eg. see Courses integration)

## Print / PDF `HP`
Enable printing and PDF exporting through the native browser interface.

**Steward obs.**
- Third-party Export to PDF features are unnecessary with modern browser capabilities. Considering a mobile-first approach, the Export to PDF has been surpassed by native screenshots and screensharing feaures.

## Draft View `MP` 
Allow Admin users to enable a Draft View, where data is sourced from a staging environment. 

**Sponsor obs.**
- Implementing a staging environment or an alternative draft-mode will require carefull consideration based on the data architecture and data flow. 

**Steward obs.**
- This feature would allow Academic Departments and Timetable Staff the prereview the timetables, minimising publishing risks.

## Management `HP`
Implement a `Management` interface with access restricted to the Timetable Staff and System Administrators only. This interface will be used to monitor the system and configure the timetable application forma. business prospective, as required in due course, such as enabling/disabling the access to timetable features and setting custom messages / notifications.

**Steward obs.**
- A simple system administration approach is recommended, as configuration changes are infrequent.

**Sponsor obs.**
- A management interface would be ideal, but a trade off between semplicity, cost and effictiveness must be found.
- Have a history of published/synced timetable data with the option to rollback to a specific point in time (aka `time-machine`)
- Have the option to suspend / restart on-demand the automated publishing/syncing of timetable data

## Admin `HP`
Implement an `Admin` interface with access restricted to system administrators only. This interface will be used to monitor the system and configure the timetable application form a technical prospective, as required in due course.

**Steward obs.**
- This interface functions mainly as a technical control panel for the SaaS vendor.

## Reporting `HP`
Implementing an automated reporting system to inform about the health status of the system, including the prompt notification of issues.
Get indepth analytics about the usage of the app, trends and behavious. Consider integrating a cookie-less analytics system to optimise reporting and minize the impact on user privacy and GDPR implications.

- Ability to access raw data from Tracing `LP`
- Build automated outputs (eg. graphs) reporting `LP`
- Integration of data back to Sponsor's environment `LP` 

### Analytics
Evaluating the implementation of a cookie-less analytics service is crucial for monitoring the usage of the timetable application. 

- GoAccess `LP` (not avaialble in a load balanced environment or for a continuous availability architecture)
- Matomo `HP`

**Sponsor obs.**
- Privacy Compliance: By not relying on cookies, the service aligns with GDPR and other privacy regulations, ensuring users' personal data is protected.
- User Experience: Simplifies the user experience by removing cookie consent prompts, leading to a smoother interaction with the application.
- Insightful Data: Facilitates comprehensive tracking of user interactions and traffic patterns without compromising privacy, providing valuable insights into how the service is used.
- Targeted Enhancements: Enables data-driven decisions to improve and optimize the application based on user behavior and preferences.

## Mobile App `MP`
Adopting a mobile-first approach, the development of a mobile app is highly beneficial for end-users, particularly students. This app can offer personalized services such as automated notifications for upcoming classes, alerts, and reminders directly to their devices.

**Steward obs.**
- Technological Relevance: In today's tech-driven environment, a mobile app is essential for meeting user expectations.
- Universal Interface: Prioritizing a universal interface suitable for mobile integration ensures seamless user experience and accessibility.
- Priority: Given the widespread use of mobile devices, this feature should be a top priority in the development process.

## AI integration `LP`

**Steward obs.**

To stay ahead of future technological trends, integrating AI into the Open Timetable Cloud could significantly enhance its service management and offerings. The following use cases illustrate potential future applications of AI:

- **Context Awareness**: Implement AI-driven notifications that remind students of upcoming events and deadlines, tailored to their schedules and locations. This feature would ensure students never miss important activities and can plan their day more efficiently.
  
- **Optimized Study Plans**: Use AI to analyze students' timetables, course requirements, and personal study habits to suggest personalized, optimized study plans. This would help students manage their workload effectively and improve academic performance.
  
- **Affinity Study Groups**: Leverage AI to identify and suggest study groups based on students' academic interests, courses, and learning styles. By connecting students with similar study needs and preferences, this feature would facilitate collaborative learning and peer support, enhancing the overall educational experience.

Integrating these AI-driven features would not only keep Open Timetable Cloud at the forefront of educational technology but also provide students with a more personalized, efficient, and supportive learning environment.




