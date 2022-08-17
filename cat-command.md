# cat command

cat short for ‘concatenate’, is a very useful command.  Using the cat command, you can create a file, view file content, concatenate files, and file output redirection.

## ****cat filename.txt****

cat filename.txt command displays the file contents. The most basic and common usage of the cat command is to read the contents of files.  

Instead of displaying the output on the terminal, you can redirect it to a file.

The below command will copy the contents of file1.txt to file2.txt using the (>) operator, this is called as Routing.

cat file1.txt >> file2.txt

![cat operation](https://user-images.githubusercontent.com/110412474/185053990-26e6c57b-4502-42d7-b99f-b17fd588e221.JPG)

                 Fig.1 :Read the Content of file1.txt and give the output on the terminal


![Routing](https://user-images.githubusercontent.com/110412474/185054264-087c57e4-35c0-4b47-883b-3b7d0a2fc511.JPG)

                  Fig.2 Routing the content of file1.txt to file2.txt

![Animation](https://user-images.githubusercontent.com/110412474/185054733-5ecabea6-fade-45bc-898f-0375223d12ad.gif)

                   gif.1: Display the content of file1.txt and routing of content file1.txt to file2.txt

                  

## ****cat -n filename.txt****

cat -n filename.txt command used to display contents of a file with line numbers.
