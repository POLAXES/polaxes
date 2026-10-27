# POL-AXES Website

Official website repository for **POL-AXES** — *Charting Political Ideological Landscapes in Europe: Fault Lines and Opportunities*.

POL-AXES is a research project studying political ideology, public opinion, and political attitudes in Europe. Its research includes the **POL-AXES Survey**, conducted in Spain, the United Kingdom, and Germany with 6,600 respondents (2,200 per country).

The project is funded by the **Fundación BBVA** through the *Prismas y Problemas* programme. Its project period runs from **23 December 2024 to 22 December 2026**.

## About this repository

This repository contains the source files and assets for the POL-AXES project website. It is intended to support maintenance, updates, and collaboration on the site.

## Repository structure

```text
POL-AXES_web/
├── index.html       # Main website page
├── style.css        # Main website styles
├── css/             # Additional stylesheets and CSS assets
├── js/              # JavaScript files
├── images/          # Website images and logos
├── downloads/       # Downloadable materials (where approved for sharing)
├── .gitignore       # Files excluded from version control
└── README.md        # Project documentation
```

The directory contents may change as the website is updated.

## Run the website locally

For a basic preview, open `index.html` in a web browser.

If some features require a local web server, open a terminal in the repository folder and run:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000> in your browser. Stop the server with `Ctrl+C`.

## Contributing and collaborating

1. **Clone** the repository using GitHub Desktop.
2. **Pull** the latest changes before making edits.
3. Update the relevant HTML, CSS, JavaScript, or asset files.
4. Preview the website locally and check that links, images, and downloads work.
5. **Commit** changes with a descriptive message and **push** them to GitHub.

For substantial or overlapping changes, use a separate branch and open a pull request for review.

> **Note:** The repository's `.gitignore` excludes selected older HTML/CSS versions and temporary files. Git history provides version tracking, so avoid creating duplicate versioned copies such as `index_v2.html` unless necessary.

## Data and downloadable resources

The `downloads/` directory may contain research materials. **Only add datasets, documents, or other assets that are approved for redistribution.** Check file size limits, privacy considerations, and any applicable third-party rights before committing files.

## Contact

For enquiries about the research project or website:

**POL-AXES research team**  
Email: [polaxes@cunef.edu](mailto:polaxes@cunef.edu)

## Funding acknowledgement

POL-AXES (*Charting Political Ideological Landscapes in Europe: Fault Lines and Opportunities*) is supported by **Fundación BBVA**, *Prismas y Problemas* programme.

## License

No open-source license has been specified for this repository. Unless a license is added, the presence of source code here does not grant permission to reuse or redistribute it. Contributions and use of third-party assets should be coordinated with the project team.
