Gerrit:
Our server: http://gerrit.megacinol.duckdns.org

Adding a remote named “gerrit”:
git remote add gerrit ssh://<userID>@megacinol.duckdns.org:29418/SilnySolver.git
Remember to fill in your own user ID.

Pushing command:
git push REMOTE HEAD:refs/for/<your_branch>
REMOTE := gerrit – if cloned from Github
REMOTE := origin – if cloned from Gerrit