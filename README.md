#productivity-tracker-react-extension

COMPANY:CODTECH IT SOLUTIONS

NAME:SAIVARDHAN ULLEMGALA

INTERN ID:CT06DR482

DOMAIN:React.js Web Development

DURATION:6 Weeks

MENTOR:Neela Santhosh Kumar

*DESCRIPTION*:This project is a fully functional Chrome Extension for Personal Productivity Tracking, built using a React-based frontend and integrated with Chrome’s Browser APIs. The main objective of this task was to create an interactive, user-focused productivity tool that helps individuals set daily goals, track their time spent on websites, and gain insights into their browsing patterns. This extension was developed as part of a frontend assignment centered around browser extensions, API interaction, and modern UI development using React.

The extension enables users to define their daily productivity goals directly within the popup interface. Once activated, the background service continuously monitors browsing activity using Chrome APIs such as tabs, storage, and runtime. It tracks the amount of time spent on different websites and organizes this information to help users understand where their attention is going throughout the day. Each tracked website’s time data is stored using Chrome’s local storage system, ensuring that the productivity insights persist even when the browser is closed or restarted.

To make the data easier to understand, the extension includes visual productivity analytics, displaying the tracked time through clean graphs, charts, and percentage summaries. This helps users quickly identify distractions, stay aware of their browsing behavior, and improve their time management. The UI is designed to be simple, minimalistic, and easy to interact with. The goal-setting section allows users to define tasks or objectives, and progress indicators help track how much of their daily goals have been achieved.

The frontend was built using React.js, chosen for its component-based design and smooth rendering capabilities, even within a small popup window. Key React features like useState and useEffect were used to manage state, synchronize settings, and update productivity charts in real time. The project is organized into reusable components including the Dashboard, GoalSetter, TimeTracker, and AnalyticsView, making the code modular, maintainable, and easy to scale.

The backend behavior of the extension, including activity tracking and event communication, was handled using a background script. This script listens for tab changes, URL updates, and idle events, then logs the active browsing duration accordingly. The event flow between popup components, content scripts, and the background service is managed through Chrome’s messaging APIs.

For development, I used Visual Studio Code (VS Code) along with essential extensions like ESLint, Prettier, and React tools to keep the project clean, consistent, and easy to debug. Build tooling was handled using Vite, which compiles the React project into static assets compatible with Chrome’s extension architecture. Git and GitHub were used for version control and project management, ensuring every update is tracked clearly and ready for deployment.

Overall, this Chrome Extension demonstrates my ability to build advanced browser tools that combine frontend React interfaces with deep integration into browser APIs. It showcases my understanding of extension architecture, background scripts, content scripts, local storage systems, and real-time UI updates. This project represents my capability to create practical, productivity-enhancing tools that support modern workflow habits and help users stay focused throughout the day.


*OUTPUT*:

<img width="555" height="748" alt="Image" src="https://github.com/user-attachments/assets/c84786b7-e8f6-48dd-9fbb-e481c6835b65" />


# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
