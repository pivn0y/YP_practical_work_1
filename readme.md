# Explanation 

## Create new repository on Git Hub

new repository name is _YP_practical_work_1_

## Create new repository local

```bash
mkdir practical_work_1
cd practical_work_1
git init
```

## Link local and remote repos

```bash
git remote add origin git@github.com:pivn0y/YP_practical_work_1.git

```

then check the link 
```bash 
git remote -v
```


## Create new commit 


## Push commit 

for the first time 
```bash 
git push -u origin main
```


```mermaid
graph LR;
  untracked -- "git add" --> staged;
  staged    -- "???"     --> tracked/comitted;

%% стрелка без текста для примера: 
  A --> B;
```