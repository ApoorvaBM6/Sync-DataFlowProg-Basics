# MAE501-students-2425

This is the project for the lab sessions of the High-level formal programming course. 
The project is updated before each lab session.

## Identity

* name: BUSUNUR-MALLIKARJUNA
* first name: Apoorva


## On the LMS:
* Lecture slides:  https://lms.isae.fr/pluginfile.php/253739/mod_resource/content/7/lustre_cours.pdf
* Labs exercises: https://lms.isae.fr/mod/resource/view.php?id=113133
* Heptagon manual: https://gitlab.inria.fr/synchrone/heptagon
* Refcard git: https://lms.isae.fr/mod/resource/view.php?id=113151

## Content of the project:
* simulation script: `hept`
* lecture examples: `lecture.ept`
* training sessions interface: `labtXX.ept` where XX is the number of the session

## Using heptagon:
At first session, a ISAE-supaero room, write in a terminal
`echo "module load opam/2.1.4" >> ~/.bashrc`
and open a new terminal window.

## Lecture workflow
For each example presented in the lecture, simulate the node:

`./hept -s node_name lecture.ept`

## Lab workflow
At the beginning of the session
* `git pull`

For each exercise:
* Code the node
* Test and simulate the node
* Stage the file `git add labXX.ept`
* Commit your changes `git commit -m "[name_node] in progress/finalized"`

At the end of the session:
* `git push`
