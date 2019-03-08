# git add remote
```
git remote rm origin
git remote add origin git@github.com:tahanjob/xxxxx.git

git remote add origin https://github.com/tahanjob/youtube-dl.git
git remote add origin https://xx:xx@github.com/tahanjob/youtube-dl.git
```
# default pull
```
git branch --set-upstream-to=origin/master master
```

# git merge
```
//Automatic merge failed; fix conflicts and then commit the result.
git config merge.tool vimdiff
git mergetool
```