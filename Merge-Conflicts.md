# Resolving merge conflicts with binary files
This is what worked for me:
* git pull origin main
* git checkout [name of problem branch]
* git merge [name of branch you're trying to merge with]
* git add [name of problem file]
* git commit -m "some commit message"

