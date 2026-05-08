# PiToTheFace Site

Static project website for the PiToTheFace sensor research project.

## Pages

- `index.html` - home page and introduction
- `readings.html` - links to the Raspberry Pi real-time reading service
- `documents.html` - research project, final report, phase 1 presentation, and weekly reports

## AWS Amplify Hosting

This repo includes `amplify.yml`, so AWS Amplify can deploy it as a static site.

1. Push this repository to GitHub.
2. In AWS Amplify, choose **Host web app**.
3. Connect the GitHub repository and branch.
4. Keep the detected build settings from `amplify.yml`.
5. Deploy.

The site does not require `npm install` or a build command.
