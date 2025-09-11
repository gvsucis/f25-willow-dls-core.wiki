# Team Description
## Summary of Technical Strengths
### Kevin Dai:
Kevin is a senior at Grand Valley State University majoring in Computer Science with a minor in Mathematics. With experience in AI, he looks to peruse a degree in the growing field of AI. With lots of experience in various engineering fields, he has a well rounded knowledge on engineering practices, project flows, and technical writing. In combination with his Computer Science skills with the engineering background, he has strong problem solving abilities and provides a unique outlook on solutions. His latest internship has provided skills in REST API's, multi-agent AI orchestration, MCP, and automation software.
### Grant Gordon:
Grant is a senior Computer Science major with a minor in Mathematics, Biology, and a certificate in Genomics and Bioinformatics. After graduation he intends to pursue a career in computational biology; using his technical computer skills to study and answer biological questions. From his work on projects in this field, Grant has experience with high performance computing, machine-learning principles, high-throughput data processing, data-oriented design, OOP, various Biomed/Pharma platforms, geocoding,  and low-level programming and optimization. These projects have developed Grants strengths in C++, Python, Java, Bash (& SLURM), C, Linux/POSIX, and Git/GitHub. Mathematically, Grant has a background in graph-theory, as well as --in the scope of machine-learning-- statistics, linear-algebra, and calculus.
### Justin Ott:
Justin is a computer science major with a mathematics and cybersecurity double minor. He is pursuing opportunities for software development after graduation. While he lacks real-world experience through an internship, Justin has gained experience with Python, C++, Java, HTML, Jira, Docker, and Git/GitHub through both personal and class projects. He also has expertise in graph theory and digital circuits, gained through courses at GVSU. Justin’s interest in full-stack development grew over the course of 3 years of computer science courses. 

## Anticipation of Growth Areas
### Kevin Dai:
Having spent some time in the field of Computer Engineering, Kevin has spent some time working with digital logic circuits. Having software to test the circuits was always a tool for him. He looks forward to learning the behind-the-scenes of what goes into a testing package for something like a circuit testing software. Not only the technical items for the project, but also being able to deploy and package projects into an npm package for future usage would be a great skill to have in his pocket. In addition to the project itself, having real world experience with working in a team and a client would is very valuable to him.
### Grant Gordon:
Grant has minimal experience with JavaScript and Node, and zero experience with typescript or front-end development in any capacity. Grant anticipates gaining experience in these languages and environments and adding them to his repertoire. With some experience with digital-circuits (JLS), Grant is exited to expand on this and get a more nuanced intuition of circuitry and how to properly test them. Lastly, Grant has not developed in larger teams on open source projects before. Learning to develop clean, professional, documented, code alongside a team of developers may be the most important area of growth from this project. 
### Justin Ott:
Justin has minimal experience with JavaScript and Node. He anticipates gaining a more in-depth understanding of these languages to further expand his ability to use these skills. With some experience with digital circuits (JLS), Justin is ready to expand on this knowledge and get a better understanding of circuits and how to create better tests for them. He also has yet to work on this style of project, where we are taking a large proof of concept such as this and expanding on it. He anticipates that this project will be a great learning experience for when he gets an internship and has to work on existing projects, and not just starting from nothing.  Lastly, Justin has yet to properly work in a team where parts of the project are not just divided between the members, meaning that he lacks experience with forking or branching projects. Learning to properly develop clean, well-documented professional code alongside a team will be the most important area of growth from this project.

# Project Description
## Background
This project focuses on the development of a Unit Test Framework for Digital Logic Circuits, with the goal of creating a TypeScript-based simulator capable of loading and testing circuits from several popular formats, including JLS, Logisim, and CircuitVerse. A proof-of-concept was previously implemented, but the design requires a significant redesign to achieve long-term maintainability, as some key components contain bugs that must be carefully re-engineered and tested. The envisioned deliverable is a tested, documented, and published npm package that not only provides clear instructions for installation and use but also includes developer-oriented documentation to support future extension and improvement. By emphasizing clean design, maintainability, and extensibility, this project has strong potential to contribute to both education and research in digital logic simulation, with the added possibility of leading to formal publication if successful.
## Description of Intended Features/Backlog
1. Core Simulator – Rebuild the proof-of-concept into a stable, maintainable digital logic simulator.
2. Circuit Importing – Support loading circuits from JLS, Logisim, and CircuitVerse formats.
3. Testing Framework – Provide a consistent system for unit testing circuits regardless of source format.
4. Bug Fixes – Resolve issues with wiring, signal propagation, and other broken components from the W25 version.
5. Documentation – Write clear user instructions and developer documentation for installation, usage, and extension.
6. npm Package Delivery – Publish the final simulator and framework as a tested npm package.
7. Maintainable Design – Ensure the codebase is modular, extensible, and easy to improve in the future.
8. Accessibility Options (Stretch Goal) – Explore support for text-based interaction or Verilog integration.

## Anticipated Platform/Tooling
* TypeScript / Node.js – Primary language and runtime for implementing the simulator and testing framework.
* npm – Packaging and publishing platform for distributing the final deliverable.
* Git / GitHub – Version control, collaboration, and issue tracking.
* Visual Studio Code – Main development environment.
* Circuit File Formats (JLS, Logisim, CircuitVerse) – Input formats supported by the import system.
* CI/CD Platform (e.g., GitHub Actions) – Continuous integration for building, testing, and verifying the npm package.

# Relevant Ethical Principles
1.01 Accept full responsibilities of their own work

3.01 Strive for high quality, acceptable cost, and a reasonable schedule, ensuring the product is usable and reliable.

3.10 Ensure adequate testing, debugging, and review of software and related documents on which they work.

3.11 Ensure adequate documentation, including significant problems discovered and solutions adopted, for any project on which they work.

5.01 Ensure good management for any project on which they work, including effective procedures for promotion of quality and reduction of risk.

7.03 Credit fully the work of others and refrain from taking undue credit.

7.04. Review the work of others in an objective, candid, and properly- documented way.

8.02 Improve their ability to create safe, reliable, and useful quality software at reasonable cost and within a reasonable time.

8.03. Improve their ability to produce accurate, informative, and well-written documentation.

8.04. Improve their understanding of the software and related documents on which they work and of the environment in which they will be used.

