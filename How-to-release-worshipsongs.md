* Go to project root directory.
* Execute below command
````java
    git checkout stable
    git pull
````
* Ensure that no uncommitted changes in **stable** branch. If any changes push to respective repository
* Merge changes from master
````java
   git merge master
````
* Change version name to respective release version(e.g 1.0.0-rc1) in build.gradle
* If it final release you must increment version code by one(if version code is 3, changed to 4).
* Push the changes 
````java
      git push
````
* Update bundle database
   
     Go to terminal and navigate to project root directory. Execute below command
````java
      ./bundle-db.sh
````
* Create tag
````java
     git tag -a <vx.x.x> -m"<message>"
````
* Push tag 
````java
      git push origin --tags
````
* To list tags
````java
      git tag -l
````

NOTE: Do not merge anything from stable to master

````java
    Conflicts during merge
    git fetch origin develop
    git checkout feature/***
    git merge FETCH_HEAD
    git commit
    git push origin HEAD
````



