
# Personal Portfolio Website

## About the Project

This repository contains my personal portfolio website, developed using HTML and CSS.

The purpose of this portfolio is to showcase my profile, technical skills, projects, educational background, certifications, achievements, and contact information in a simple and professional manner.

It also provides an option to download my resume and access my GitHub and LinkedIn profiles.

## Features

- Clean and responsive portfolio design.
- Navigation bar for easy access to different sections.
- Personal introduction and profile information.
- Technical skills and technologies.
- Academic and personal projects.
- Educational qualifications.
- Certifications and achievements.
- Resume download option.
- GitHub and LinkedIn profile links.
- Contact information.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure and content of the website |
| CSS3 | Styling, layout and responsive design |
| Git | Version control |
| GitHub | Remote repository and project hosting |
| VS Code | Code editor |

## Project Structure
```
Portfolio/
│
├── Resume/
│   └── DelipResume.pdf
│
├── index.html
│
├── style.css
│
└── README.md
```
## Website Sections

1. **Home:** Introduction, professional interests and resume download.
2. **About:** Academic background and personal introduction.
3. **Skills:** Programming languages, databases, tools and cloud technologies.
4. **Projects:** Details of my technical projects.
5. **Education:** Academic qualifications and CGPA.
6. **Certifications:** Completed certifications.
7. **Achievements:** Research paper presentation details.
8. **Contact:** Email, GitHub and LinkedIn information.

## Development Process

The following steps were followed to develop this portfolio website:

### Step 1: Project Setup

- Created a project folder named Portfolio.
- Opened the folder using Visual Studio Code.
- Created two files: `index.html` and `style.css`.
- Created a `Resume` folder to store my PDF resume.

### Step 2: HTML Development

- Created the basic HTML document structure.
- Added navigation links to different portfolio sections.
- Developed the Home, About, Skills, Projects, Education, Certifications, Achievements and Contact sections.
- Added GitHub and LinkedIn profile links.
- Added a resume download option using the HTML anchor tag.

### Step 3: CSS Styling

- Connected the external CSS file to the HTML document.
- Designed the navigation bar, buttons, cards and sections.
- Applied consistent typography, spacing and colours.
- Added responsive styling for different screen sizes.

### Step 4: Resume Integration

- Stored my resume as `DelipResume.pdf` inside the `Resume` folder.
- Connected the PDF file to the Download Resume button using a relative file path.

### Step 5: Git and GitHub Integration

- Used Git to track project changes.
- Created a GitHub repository named `Portfolio`.
- Connected the local project folder to the GitHub remote repository.
- Committed the project files.
- Pushed the local code to GitHub using Git commands.

## Git and GitHub Commands

The following commands were used to upload the project from VS Code to GitHub.

### 1. Initialize Git

```bash
git init
```

Initializes a new Git repository in the project folder.

### 2. Check Repository Status

```bash
git status
```

Displays modified, untracked and staged files.

### 3. Add Files to Staging Area

```bash
git add .
```

Adds all project files to the staging area.

### 4. Commit Changes

```bash
git commit -m "Initial portfolio commit"
```

Creates a commit with the project changes.

### 5. Rename the Branch

```bash
git branch -M master
```

Renames the current branch to master.

### 6. Connect to GitHub Repository

```bash
git remote add origin https://github.com/DELIPKUMARAN07-G/Portfolio.git
```

Connects the local Git repository to the GitHub remote repository.

### 7. Verify Remote Connection

```bash
git remote -v
```

Displays the configured remote repository URLs.

### 8. Push Code to GitHub

```bash
git push -u origin master
```

Uploads the local master branch to GitHub and establishes upstream tracking.

### 9. Push Future Changes

Whenever changes are made to the project, use:

```bash
git add .
git commit -m "Updated portfolio"
git push origin master
```

These commands stage the changes, create a new commit and push the changes to GitHub.

## Git Identity Configuration

Configured the Git commit author information using:

```bash
git config --local user.name "DELIPKUMARAN07-G"
```

```bash
git config --local user.email "YOUR_GITHUB_EMAIL"
```

To verify the configuration:

```bash
git config user.name
git config user.email
```

**Note:** Git identity determines the author information displayed on commits. GitHub authentication is handled separately.

## GitHub Repository

Repository Link:

https://github.com/DELIPKUMARAN07-G/Portfolio

## Author

**Delipkumaran G**

Electronics and Communication Engineering Student  
Bannari Amman Institute of Technology

- GitHub: https://github.com/DELIPKUMARAN07-G
- LinkedIn: https://linkedin.com/in/delip-kumaran-g-58039b32a
- Email: delipkumaran07@gmail.com

---

*This project was developed to showcase my technical skills, projects and learning journey in software development.*
