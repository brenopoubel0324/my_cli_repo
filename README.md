# my_cli_repo

[Português do Brasil](README.pt-BR.md)

Use [myfile.txt](myfile.txt) to compare a file in your working directory with its last committed version. The example text is “Projeto Fantástico”.

From the repository root, run

~~~sh
git show HEAD:myfile.txt
git diff HEAD -- myfile.txt
~~~

The first command reads the committed file even when you have local edits. The second shows the difference. An empty diff means the tracked content matches HEAD. You can also [browse the file history](https://github.com/brenopoubel0324/my_cli_repo/commits/main/myfile.txt).
