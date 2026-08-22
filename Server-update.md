# Do this in IDEA
1. Commit the changes in git Do not forget gradle version bumps
2. Log in to docker
3. Run gradle task in side menu JIB

# Do this when want to run docker image in server
the magic command
* docker run -d --env-file /root/meeting.env -p 127.0.0.1:8081:8081 -v /root/meeting-db:/app/database {repo_name:version}
