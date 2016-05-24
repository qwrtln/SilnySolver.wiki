#Our server
http://gerrit.megacinol.duckdns.org

#Adding a remote named “gerrit”

git remote add gerrit ssh://_userID_@megacinol.duckdns.org:29418/SilnySolver.git

Remember to fill in your own user ID.

#Pushing command
git push origin HEAD:refs/for/\<your_branch\>