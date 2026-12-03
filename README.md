# Salary Claim Application

An ASP.NET Web Forms coursework project scaffold for a salary/claim submission workflow, written in C#.

## Current repository status

The current source includes a Web Forms claim page and its code-behind. The inspected claim-page code-behind is empty, so this repository should currently be treated as an early scaffold rather than a completed claim-management system.

## Technology

- C#
- ASP.NET Web Forms
- .NET Framework (see the project file for the exact target)
- Visual Studio

## Run

1. Install Visual Studio with the ASP.NET and web development workload.
2. Open the solution file.
3. Restore the NuGet packages listed in `packages.config`.
4. Build and run using IIS Express.

## Recommended next steps

- Implement server-side validation and a complete claim submission workflow.
- Add persistent storage with parameterised SQL commands or Entity Framework.
- Configure the database connection outside source code.
- Add authentication and role-based access for lecturers and coordinators.
- Validate uploaded files by extension, content and size; store them outside the public web root.
- Add automated tests and screenshots of working flows.

No completed workflow, security assurance or build status is claimed by this README.
