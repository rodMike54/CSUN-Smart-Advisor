# CSUN-Smart-Advisor
Academic advisement web application deployed in a virtualized network environment using Proxmox, Ubuntu, Apache, BIND9, HTML, CSS and JavaScript. Features degree tracking, GPA projections, semester planning and rule-based academic recommendations.

# CSUN Smart Advisor

## Project Overview

CSUN Smart Advisor is an unofficial academic advisement web application developed for COMP 539 at California State University, Northridge.

The purpose of this project was to combine web application development with network infrastructure, Linux system administration, DNS configuration and web server deployment.

The application allows Computer Science students to track academic progress, calculate projected GPAs, plan future semesters and receive rule-based academic recommendations.

## Technologies Used

| Technology | Purpose |
|---|---|
| Proxmox | Virtualization environment |
| Ubuntu | Linux server administration |
| Windows | Client-side connectivity testing |
| Apache2 | Web server hosting |
| BIND9 | DNS services |
| HTML | Website structure |
| CSS | Website styling |
| JavaScript | Application functionality |
| localStorage | Persistent browser storage |
| Firefox Developer Tools | Debugging and testing |

## Application Features

- Student dashboard
- Computer Science degree requirement checklist
- Academic progress calculation
- Projected cumulative GPA calculator
- Semester course planner
- Automatic semester unit calculation
- Persistent browser storage
- Rule-based academic recommendations

## System Architecture

The application was deployed within a Proxmox virtualized environment containing Ubuntu and Windows virtual machines.

The Ubuntu server hosted the website using Apache and provided DNS services through BIND9. The Windows virtual machine was used as a separate client to verify network connectivity and website accessibility.

Application logic was implemented using JavaScript, with selected student information stored locally in the browser.

## Testing and Validation

The following functionality was successfully tested:

- Apache and BIND9 service availability
- DNS hostname resolution
- HTTP 200 OK response
- Apache configuration validation
- Website accessibility from Ubuntu and Windows
- Degree requirement progress calculations
- GPA calculations
- Semester course addition and removal
- Persistent storage after refreshing the website
- Academic recommendation generation
- Application backup and file comparison

## Troubleshooting

During development, several JavaScript syntax and runtime errors prevented portions of the application from functioning correctly.

I used browser developer tools and Linux terminal commands to identify and resolve issues involving DOM methods, HTML element identifiers, CSS selectors and inconsistent localStorage keys.

After correcting these issues, I repeated the application tests to verify functionality.

## Project Documentation

The technical project report contains screenshots, implementation details, testing results and troubleshooting procedures.

[View Technical Project Report](documentation/CSUN-Smart-Advisor-Project.pdf)

## Skills Demonstrated

- Linux system administration
- Network configuration and troubleshooting
- DNS administration
- Web server deployment
- Virtual machine management
- Web application development
- Software debugging
- Technical documentation
- Backup and verification procedures

## Future Improvements

- Recreate the infrastructure in a personal virtualized lab.
- Implement HTTPS encryption.
- Introduce database-backed storage.
- Implement user authentication and authorization.
- Improve academic prerequisite validation.
- Implement automated application testing.
- Review application security and input validation.

## Disclaimer

This project was developed for educational purposes and is not an official CSUN academic advisement service. Recommendations are rule-based and do not replace official academic advising.

The original deployment operated within a university lab environment. Private network configurations and credentials are not included in this repository.


Michael Rodriguez

Computer Science

California State University, Northridge

December 2026
