ID: 22
Name: Add some information about the repository history

My task was to create file history.txt and answer the following questions:
1) How many commits have been made in the repository?
2) How many different commits have affected the file 
   index.html?
3) When was the first commit made?
4) What branches exist in the repository?

Here is how I got answers:
1) Looked from github page. 
2) Used git log index.txt command in git bash and counted 
   commits. 
3) Used git log --skip=36 command in git bash and looked 
   for the date of the commit.
4) Used git branch command in git bash.

Pull request link: https://github.com/cse-2019/cse-prac6-pm/pull/69
My reviewer: Enrih Sinilaid

I was asked to review issue #23 As a <visitor>, I want to <see full list of tools> to <know what was covered in the lesson>. Author changed 3 lines in the file index.html. It was OK and I didn't ask for changes.