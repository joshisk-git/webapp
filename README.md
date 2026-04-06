# WebApp Project

This project is a simple web application created as part of a version control and deployment assignment. The main goal of this project is to demonstrate proper Git workflow, branching strategy, and server configuration using both Nginx and Apache.

The project includes basic HTML pages such as index.html and about.html, along with a simple CSS file for styling. In addition, server configuration files for both Nginx and Apache have been included to simulate real-world deployment scenarios.

Version control is managed using Git. A separate develop branch is used for ongoing work, which is later merged into the main branch to maintain stability. This workflow reflects industry practices where development and production environments are separated.

The nginx.conf file contains configuration for serving static content efficiently, while apache.conf demonstrates similar functionality using Apache’s configuration style.

Deployment notes:
To deploy this application, place the files in the web server root directory (e.g., /var/www/html). Configure either Nginx or Apache using the provided configuration files. Restart the server after applying changes.

This project helps build foundational skills in Git, Linux, and web server management.
