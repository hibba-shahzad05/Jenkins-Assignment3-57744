# NovaTech Solutions Website

## Project description
NovaTech Solutions is a fictional software company website created for DevOps Assignment 3. It is a single-page static website containing a welcome heading, About Us section, Our Services section, and a visible release label (`Version 1.0`).

## Files
- `index.html` — complete website, including embedded CSS.
- `README.md` — project information and deployment instructions.

## Prerequisites
- A GitHub account and Git.
- Docker Desktop running in Linux-container mode.
- A local Jenkins controller with the Jenkins Pipeline and Git plugins.
- An Nginx container configured to serve the assignment's shared website directory.

## Deployment method
The assignment pipeline checks out the `main` branch from GitHub, verifies that `index.html` exists and contains the required heading/marker, and then copies the verified file to the configured website deployment directory. The Nginx container serves that directory through a read-only volume mount.

Only the website file should be exposed to Nginx. Do not mount or expose the Jenkins home directory.

## Expected local URL
http://localhost:9090

The URL will work after the Jenkins pipeline successfully deploys `index.html` and the Nginx container is running with the correct port mapping.

## Assignment notes
- Initial release label: `Version 1.0`
- Suggested first commit: `Initial website structure`
- Suggested second commit: `Add website styling and content`
- Record the full baseline commit SHA from GitHub after the initial commits are pushed to `main`.
