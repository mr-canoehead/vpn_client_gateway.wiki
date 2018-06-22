Please note that this project is currently frozen. Pull requests created after 8-June-2018 will not be considered for merging*.

The project is undergoing a significant development effort that includes:
- rewriting the server functions as a Python Flask application
- adding near real-time VPN status monitoring to the Management web page
- implementing Websockets for status update / server change notifications
- switching web servers from lighttpd to nginx

As of 22-June-2018 the majority of this work has been completed. My goal is to have these changes completed and tested by 30-June-2018. If you are interested in 'beta testing' the new release, please notify me via email and I'll provide you with a zip of my development branch and a draft of the revised installation procedure.

\* Pull requests to fix Severity 1 issues will be considered. A Severity 1 issue is one that affects critical functionality or critical data, and does not have a workaround. Examples of a Severity 1 issue are: unsuccessful installation, complete failure of a major feature.