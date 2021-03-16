Problem 1: HAProxy round robin does not play nice with multipage websites when one is down

Solution 1: Change the HAProxy config to leastconn, and make sure the health checks are working properly.

Problem 2: Port 8080 for wiki.js

Solution 2: Disable the initial apache2 server to free up port 80 and restart the docker container replacing the 8080:3000 option with 80:3000.

Problem 3: Databases might not sync backwards I.E. clone > master rather than the normal master > clone
 
Solution 3: I haven't confirmed if this is the case but based on my setup for the databases both u2 and u3 sync from u1 so I think if they get updated they won't push that back to u1. The solution would most likely be a total change in redundancy architecture to something like a star style architecture rather than the parent child style we have.