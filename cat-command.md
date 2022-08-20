# cat command

cat short for ‘concatenate’, is a very useful command.  Using the cat command, you can create a file, view file content, concatenate files, and file output redirection.

# cat command and it's variations

The below figure represents the cat command variations.

![cat command variations](https://user-images.githubusercontent.com/110448056/185398017-1d6a605a-0ba3-44c6-90c1-e762c12f9cca.png)
                           
                                       Figure.1.Representation of cat command variation

## ****cat command cheat sheet****

Sr No. | **cat command with different options**         | **description**                                                                   | 
|:---|:------------------------------------------ | :-------------------------------------------------------------------------------------|
1|[cat filename](https://github.com/muneeb-mbytes/linux_course/wiki/cat-command#cat-filenametxt) | Displays the file contents   |       
2|[cat -n filename](https://github.com/muneeb-mbytes/linux_course/wiki/cat-command#cat--n-filename)|Display contents of a file with line numbers | 
3|[cat --help](https://github.com/muneeb-mbytes/linux_course/wiki/cat-command#cat---help)|List all cat command options |

              Tabular column.1. cat command cheat sheet


## ****cat filename.txt****

cat filename.txt command displays the file contents. The most basic and common usage of the cat command is to read the contents of files.Instead of displaying the output on the terminal, you can redirect it to a file.  

****Syntax****: cat filename

****Example****: cat file1.txt

The below command will copy the contents of file1.txt to file2.txt using the (>) operator, this is called as Routing.

cat file1.txt > file2.txt  

The below figure shows the output of cat file1.txt, where the file1.txt content is displayed on the terminal.

![1](https://user-images.githubusercontent.com/110448382/185370554-8a348986-8a99-4f7a-a5ca-43b0303b2b7d.png)

                 Fig.1 :Read the Content of file1.txt and give the output on the terminal

The below figure shows the output of cat file1.txt >> file2.txt, where the output of cat file1.txt will be routed to file2.

![2](https://user-images.githubusercontent.com/110448382/185370655-1adc50c2-811f-4b71-afc6-bad848c1c70f.png)

                    Fig.2 Routing the content of file1.txt to file2.txt        
                     

The below GIF shows the process of sourcing scripting file and running cat command with routing that output to another file, file2.txt.  

![Animation](https://user-images.githubusercontent.com/110412474/185054733-5ecabea6-fade-45bc-898f-0375223d12ad.gif)

                   gif.1: Process of sourcing cat file1.txt file and routing the output to file2


****Link to GitHub lab****: https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/cat_command/cat.csh

---


## ****cat -n filename****

cat -n filename command used to display contents of a file with line numbers.  

****Syntax****: cat -n filename  

****Example****: cat -n filename.txt  

The below figure shows the output of cat -n file1.txt, where it will display the content of file1 with the line numbers.  

![3](https://user-images.githubusercontent.com/110448382/185370787-5a340650-fa06-422a-bd96-2bcad6384a02.png)

                    Fig.4: Display the content in the file1.txt along with the line numbers in the terminal

The below GIF shows the whole process from sourcing scripting file till the output.          

![cat-n](https://user-images.githubusercontent.com/110412474/185062936-a97f8ad0-2b39-4107-9896-b1fca364b18e.gif)

                              gif.2: Process of sourcing cat -n file1.txt


****Link to GitHub lab****: https://github.com/muneeb-mbytes/linux_course/blob/b7_team_kachori/cat_command/cat-n.csh


---

## ****cat --help****

****Syntax****: cat --help

To list all cat command options, type cat --help. The system lists all available options.  

---

****To learn df command****:https://github.com/muneeb-mbytes/linux_course/wiki/df-and-du-command 


                            
