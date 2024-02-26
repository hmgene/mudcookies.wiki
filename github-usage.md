## Personal Access token
1. go git home (not repository) and click setting
2. click Developer Setting
3. Make Personal Access Token and use this as a password
4. Save it in the terminal
```
## example
git clone https://github.com/hmgene/coreA.git
cd coreA
#Edit ./git/config 
[remote "origin"]
        url = https://<youraccount>:<token>@github.com/hmgene/coreA.git
        fetch = +refs/heads/*:refs/remotes/origin/*
git pull

## save and avoid reenterring
git config credential.helper store
```