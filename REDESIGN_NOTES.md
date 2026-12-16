# CyFort Academy redesign

This package refreshes the existing CyFort Academy site using a ThinkCloudly-inspired training-platform structure while retaining Cyber Fortress Technologies branding and the original logo assets unchanged.

## Design updates
- Light, clean training-academy visual style with a responsive top navigation.
- Reworked hero section focused on cybersecurity and career-ready skills.
- Added a programme discovery section with pathways into the existing CCRA-GP, framework library, browser labs, and assessments.
- Added responsive programme cards and learning-pathway highlights.
- Retained existing sections, learner portal, progress, certificate verification, course search, AI chat, browser labs, assessments, scripts, assets and backend configuration.
- Original `cyfort-logo.png` and `cyfort-logo.png.png` files are included unchanged.

## Important implementation notes
- This is a front-end redesign and navigation enhancement of the supplied project, not a copy of ThinkCloudly's proprietary source or assets.
- The existing Apps Script endpoint and current client-side integration are preserved.
- Existing backend capabilities, payment processing, secure learner accounts, live-class delivery, email automation and instructor administration have not been invented or represented as newly implemented.
- The supplied README already documents that browser lab scores are local-browser demonstration records and are not secure certification evidence. Production deployment should use server-side authentication, grading, audit logging and certificate issuance.

## Deployment
Upload the contents of this package to the same directory/repository as the current CyFort Academy website. Keep the existing live backend deployment and Apps Script project. Test the learner sign-in, enrolment, progress, assessment, lab and certificate-verification workflows after deployment.
