# About

This is the repository serving as a "quiz engine/flash card engine" for the Q&A topics provided in the "knowledge base" repository.  

# How it works

The example knowledge base is here: [https://github.com/PauliusMacernis/KnowledgeBase](https://github.com/PauliusMacernis/KnowledgeBase); you have to [clone](https://www.git-scm.com/docs/git-clone) the knowledge base into `kb dir` of this repository.  

# Run

`docker run -dit --name quiz.macernis.com -p 8080:80 -v "$PWD":/usr/local/apache2/htdocs/ httpd:2.4`

# Install

`cd kb`  
`rm .gitkeep && git clone git@github.com:PauliusMacernis/KnowledgeBase.git .`  
`cd ..`
`php --version` (we check if you do have PHP installed, you must have it)
`php composer.phar install`  
