Welcome to the Resume-Relevance-score wiki!

                                                        
Project: Resume Relevance Score
Technologies Stack: Hadoop, hive, python 

Use Cases: This project will utilize the output of indeed resume list. Indeed resume list gives the user list of resume based on contextual analysis of resume database. However this list is still too big for the recruiter for immediate action.In this project we intend to provide the recruiter with relevance score. This relevance score will be useful to provide most relevant resume as per job description. 

Inputs – 
Sources: Internal Recommendation databases and Linked-In data extract.
Profile Name and Email Address from Recruiter list.
Skills from job description.

Algorithm: 
Part1 - 
If internal name and email matches linked-In name and email then proceed below.
Else show message “No Linked-In profile found” 
Exit;
Part2 - 
If recommendation score greater than 5.  Check endorsement score matching with skills.
If endorsement score greater than 7 then relevance equal to true. 
Or relevance score equal to Avg of (sum of endorsement and recommendation)  
Else not relevant or relevance score equals zero.
If internal recommendation score is greater than 5 then add to existing relevance score. 
Save relevance score in list 
Exit;  
Output: Resume list with relevance score.
