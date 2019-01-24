1) Make sure `dev` contains what is going to be the next release ;)

2) Fire those:
```
git checkout stable
git merge dev
git tag <version>
git push origin <version>
```

3) Draft a new release on github: https://github.com/pwndbg/pwndbg/releases/new
* make sure to set proper tag
* compose a list of contributors and mention them in the release; this can be done with `git log --pretty=format:"%an" <OLDTAG>..<NEWTAG> | sort | uniq`
* write a changelog

4) Push release <3