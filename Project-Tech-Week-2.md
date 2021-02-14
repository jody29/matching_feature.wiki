## Git Research

### Commits
7 Rules for git commit messages
```
1. Seperate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capatalize the subject line
4. Do not send the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs how
```

### Strategies

![Schermafbeelding 2021-02-14 om 02 19 44](https://user-images.githubusercontent.com/66092262/107865858-21a5c480-6e6b-11eb-8e0e-198d1ceb0cd1.png "Development Model Image")
<br>*Development Model Image*
<br>
<br>
We consider origin/master to be the main branch where the source code of HEAD always reflects a production-ready state. We consider origin/develop to be the main branch where the source code of HEAD always reflects a state with the latest delivered development changes for the next release. Some would call this the “integration branch”. This is where any automatic nightly builds are built from. When the source code in the develop branch reaches a stable point and is ready to be released, all of the changes should be merged back into master

![Schermafbeelding 2021-02-14 om 02 32 10](https://user-images.githubusercontent.com/66092262/107866017-db516500-6e6c-11eb-9cfb-7e3113e8f4d1.png)
<br>*Feature branching Model*
<br>
<br>
Feature branches (or sometimes called topic branches) are used to develop new features for the upcoming or a distant future release. When starting development of a feature, the target release in which this feature will be incorporated may well be unknown at that point. The essence of a feature branch is that it exists as long as the feature is in development, but will eventually be merged back into develop (to definitely add the new feature to the upcoming release) or discarded (in case of a disappointing experiment).

## Git Strategy
For my own git strategy, I will use the Development Model branches. I will push changes to the development branch and then each week i will merge the main branch with the development branch. The commit messages will be written like this: 
```
$ git commit -m '[update/add/delete] commit message' 
```