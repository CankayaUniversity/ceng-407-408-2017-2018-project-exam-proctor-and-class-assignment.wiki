                   ## **LITERATURE REVIEW FOR EXAM PROCTOR AND CLASS ASSIGNMENT PROJECT**
                                     
                                     DENİZ ÇIKIŞ & ELİF KOÇ & BAŞAK ERGİN
                                           Çankaya University, Turkey   

                     ### **1.Abstract ** ###
   The scheduling of classes and exams in almost all schools and universities is a key problem. With our project, we aim to develop a system that distributes exams performed at an educational organization to the classes correctly by arranging suitable proctors. The essential goal of this project is to prevent overlaps and conflicts between any exam dates, classrooms and supervisors of the exam. This system does not provide manual intervention so that overlaps and conflicts will not occur. When we decided to make this program we investigated other researches as explained in the below.

                    ### **2.Literature Review**
   Several researches have tackled the proctor and class assignment problem [1]-[19]. Vasupongayya et al. [1] focused on the developing an examination management systems, in order to manage the examination both the examination room assignments and the examination proctor assignments in each room. This project is a web-based application. The developed software allows the examination proctors to select their scheduled time online while each subject assigned to each available examination room according to its type and the room capacity. The developed system is evaluated using real data by prospective users of the system. The Greedy algorithm is used with a simple priority function. All subjects are sorted according to the number of the students in the subject from large class size to small class size. The algorithm assigned rooms for each day by separating morning section and afternoon section. At each section of the day, all subjects of that time are sorted according to their class size from large to small size. The accessible rooms of that time are also sorted according to their capacity from large room to small room. The algorithm then maps the large subjects to the large room. However, the whole subject might not fit in one room because some seats must be assigned to other subjects. The algorithm stops when there is no subject left to be assigned or there is no seat available. 

   To provide decision-making support to reassign methods and attributes to classes in a class diagram is the aim of the study performed by Browman et al.[2]. Their solution is based on a multi-objective genetic algorithm (MOGA) and uses class coupling and cohesion measurement for defining fitness functions. Their MOGA takes as input a class diagram to be optimized and suggests possible improvements to it.

   Jain et al. [3] considered a special type of multi-label learning where class assignments of training examples are incomplete. They proposed a ranking based multi-label learning framework that explicitly addresses the challenge of learning from incompletely labeled data by exploiting the group lasso technique combine the ranking errors. They presented a learning algorithm that in empirically shown to be efficient for solving the related optimization problem. Their empirical study showed that the proposed framework is more effective than the state-of-the-art algorithms for multi-label learning in dealing with incompletely labeled data. 

   In study of Marti et al. [4] paper they presented an algorithm to assign proctors to exams. The NP-hard problem is related to the generalized assignment problem with multiple objectives. The problem consists of assigning teaching assistants to proctor final exams at a university. They formulated this problem as an integer program (IP) with a weighted objective that combines a preference function and a workload-fairness function. They developed a scatter search procedure and compare its outcome with solutions found by solving the IP model with CPLEX 6.5

   Additionally, Koide et al. [5] introduced a prototype spreadsheet-based system for an examination proctor assignment task. The task is modeled mathematically as a mixed integer programing problem which is preferable for general users to comprehend system mechanism. The model considers availability of assigned members as well as load balance for assigned members charged by the assignment. Resulting assignments outputted by the developed system are desirable for practical datasets. In brief, they used some different modelling types and systems such as mathematical modeling, VBA (Visual Basic for Application) and solving Problem EPA by CPLEX[6].

   Finally, there several studies focusing on timetable scheduling. Over the last thirty to forty years, a great achievement has been made to establish timetable procedures. The problems tackled by such procedures include examination timetabling, in which a set of exams is to be scheduled over a set of time periods, and course timetabling, where a set of courses must be scheduled over the length of an entire semester. Timetabling problems are often complicated by numerous constraints; for instance, in the examination timetabling problem, students should not be scheduled to take two exams at the same time. These constraints are typically divided into hard constraints, which must not be violated (in the course timetabling problem, a hard constraint might be that no teacher is scheduled to teach two classes at once), and soft constraints, which possess a penalty for being violated (in the examination timetabling problem, a soft constraint might be to minimize the number of students who take two exams back-to-back). Because of the number and variety of constraints, such timetabling problems typically constitute NP-hard problems that are quite difficult to solve manually. This has led to an increased emphasis on finding effective automated timetabling algorithms. Traditional techniques tested in timetabling include direct heuristics [8], which fill up the timetable one event at a time and resolve conflicts by swapping exams, and a reduction to the graph coloring problem [9], where events are associated with vertices of a graph and edges with potential conflicts. More modern heuristics include memetic [10] and genetic algorithms [11,12,13], which use techniques inspired by evolutionary biology; simulated annealing algorithms [14,15], where non-improving solutions are permitted with progressively decreasing probability; taboo search heuristics [16,17,18], where a list of recently visited timetables are forbidden to be visited; and constraint logic programming approaches [19], which are based on applying declarative logic programming systems to constraint satisfaction problems[7].

   In summary, there are so many researches and projects about usable timetable scheduling with using complexed algorithms and programming. Our researched focused on the most understandable and adaptable programs to achieve our goals and desired outcomes.  


**REFERENCES**

[1] Vasupongayya, Noodam, and Kongyong(2013), Developing Examination Management System: Senior Capstone Project, World Academy of Science, Engineering and Technology International Journal of Computer and Information Engineering, Vol:7, No:7

[2] Bowman, Labiche, and Briand (2010), “Solving the Class Responsibility Assignment Problem in Object-Oriented Analysis with Multi-Objective Genetic Algorithms”, IEEE Transactions on Software Engineering, Vol:36

[3] Jain, Rong Jin, and Bucak, Multi-label learning with incomplete class assignments, Vol. 00, pp. 2801-2808, 2011, doi:10.1109/CVPR.2011.5995734

[4] Marti, Lourenço, and Laguna, Assigning Proctors to Exams with Scatter Search, University of Valencia, University of Colorado.

[5] Takeshi Koide and Kana Iwata, Member, IAENG (2014, 22-24 October), “Prototype System Development for Examination Proctor Assignment Problem Using Mixed Integer Programing”, Proceedings of the World Congress on Engineering and Computer Science 2014 Vol II WCECS 2014, San Francisco, USA

[6] IBM CPLEX Optimizer, http://www-01.ibm.com/software/commerce/optimization/cplex-optimizer/

[7]Burke, E., & Rudová, H. (2006), Practice and theory of automated timetabling VI: proceedings of the 6th international conference ...: 30th August - 1st September 2006, Faculty of Informatics, Masaryk University Brno, Czech Republic. Brno: Masaryk University.

[8] Junginger, W.(1986): Timetabling in Germany – a survey. Interfaces 16, 66–74   
 
[9] Neufeld, G., Tartar, J. (1974), Graph coloring conditions for the existence of solutions to the timetable problem. Communications of the ACM 17, 450–453 

[10] Burke, E.K., Newall, J., Weare, R. (1996),  A memetic algorithm for university exam timetabling. In: Burke, E.K., Ross, P. (eds.) Practice and Theory of Automated Timetabling. LNCS, vol. 1153, pp. 241–250. Springer, Heidelberg

[11] Burke, E.K., Elliman, D., Weare, R. (1995), A hybrid genetic algorithm for highly constrained timetabling problems. In: Proceedings of the 6th International Conference on Genetic Algorithms, Pittsburgh, PA, pp. 605–610. Morgan Kaufmann, San Mateo, CA

[12] Corne, D., Ross, P., Fang, H. (1994), Fast practical evolutionary timetabling. In: Fogarty, T.C. (ed.) Evolutionary Computing. LNCS, vol. 865, pp. 251–263. Springer, Heidelberg

[13] Fang, H.(1994, September), Genetic algorithms in timetabling and scheduling. Ph.D. Dissertation, University of Edinburgh

[14] Bullnheimer, B. (1998), An examination scheduling model to maximize students’ study time. In: Burke, E.K., Carter, M. (eds.) PATAT 1997. LNCS, vol. 1408, pp. 78–91. Springer, Heidelberg 

[15] Thompson, J., Dowsland, K. (1998), A robust simulated annealing based examination timetabling system. Computers and Operations Research 25, 637–648 

[16] Abdullah, S., Ahmadi, S., Burke, E.K., Dror, M., McCollum, B.(2007), A tabu-based large neighbourhood search methodology for the capacitated examination timetabling problem. Journal of the Operational Research Society 

[17] Colorni, A., Dorigo, M., Maniezzo, V. (1998), Metaheuristics for high-school timetabling. Computational Optimization and Applications 9, 275–298 

[18] Schaerf, A. (1999), Local search techniques for large high school timetabling problems. IEEE Transactions on Systems, Man, and Cybernetics – Part A: Systems and Humans 29, 368–377 

[19] Cheng, C., Kang, L., Leung, N., White, G.(1996) Investigations of a constraint logic programming approach to university timetabling. In: Burke, E.K., Ross, P. (eds.) Practice and Theory of Automated Timetabling. LNCS, vol. 1153, pp. 112–129. Springer, Heidelberg 



