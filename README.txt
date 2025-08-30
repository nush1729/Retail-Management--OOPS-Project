Project - Retail Management
Course - Structured and Object Oriented Programming(BCSE102L/P)

Members-
Ridhima Joshi(23BDS0036)
Reenu Biju(23BCE2241)
Devesh Atul Mahajan(23BCE0801)
Shourya Madan(23BCE0767)
Rakshit Garg(23BCE0790)
Lil Nehan Nadeem(23BCE0306)
Rishik Bansal(23BKT0046)
Anushka Nair(23BKT0040)


*****IMPORTANT WARNING******

The program uses conio header file which may not be available in linux/clang based systems.
*Recompile the program only if you are on windows.*
There is a main.exe given in the folder which will work fine on both linux and windows
Terminal: Windows - main
	  Linux	 - ./main.exe
*****************************

NAVIGATION-
README(this file)
main.exe - backup executable file in case something goes wrong(as mentioned in the warning)
[Folders]:
Project - has the main.cpp and header files of the project(and the compiled exe)
Team Docs - related documents and the Project Video

Issues faced
1) Why we included vectors- So as to store each product in the fie in the RAM as an object of the desired class and then cary out the necessary operations(Add, Delete, Update, Display) on the object itself. In this way we have incorporated the OOPs concepts else it was just simple file handling
2) Esc ambiguity- Solved by using _getch() included in the <conio.h> header file and using the ASCII value i.e. 27 for the same
3) Linking the billing header file to the inventory management part where we needed access to product.txt file

