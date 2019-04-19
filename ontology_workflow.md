[GO daily workflow](https://go-ontology.readthedocs.io/en/latest/DailyWorkflow.html)

Work flow to make changes to github repo via pull requests [see GO Daily workflow](https://go-ontology.readthedocs.io/en/latest/DailyWorkflow.html)

First on github start an issue, then get an issue number from example 666

Next checkout a branch corresponding to that issue. 
``git checkout -b issue-666``

workflow for patterns
run this to change the line formatting from unix to CRLF
``./unix2dos.sh ../modules/chemical_concentration.csv``

commit/add a file (all files staged to commit) with a message
``git commit -am 'added utility to convert files form unix line format to CRLF'``

push my branch of an issue to origin to create a pull request 
``git push origin issue-666``

Finally on github an editor can view the pull request and if the build checks and everything is ok:
click ``Merge Pull Request``

``git checkout master``

To delete the branch:

git pull (to get the new origin with the merged branch. 

git branch -d issue-674



# git workflow again:

``git checkout -b issue-686``

do stuff to a file (or more)

``git commit -am 'fixes #686'`` **DON'T FORGET TO do the fixes!!!**

``git push origin issue-686``

``git checkout master``

On github: 

compare pull-request (in yellow) -> create pull request 

wait for checks

merge pull request -> confirm merge

delete branch



# make

``make modules/ebi_biomes.owl``

``sudo ./run.sh make all_modules``
