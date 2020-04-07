# Purpose

Canvas’ native grading tool can be very slow. Wait for a student’s assignment to load; read it; enter the grade; wait for the next assignment to load. When grading a large mass of student writing on a credit/no-credit basis, the additional seconds add up.

This tool runs on a private mini-server and displays all your students’ assignments together on one page. It allows you to read all the assignments in one pass, using a button to change the grade where necessary, before clicking another button at the end to upload the grades. 

The notebook: https://nbviewer.jupyter.org/github/AdamSwenson/CanvasHacks/blob/master/Notebooks/Credit%20only%20assignment%20tools.ipynb?flush_cache=true

# Video instructions
CanvasHacks - Credit / no-credit assignments (1): Getting canvas token and course ids
https://youtu.be/DapRNOxl4z0

CanvasHacks - Credit / no-credit assignments (2): Starting the Binder server
https://youtu.be/9Odqk8sjl_0

CanvasHacks - Credit / no-credit assignments (3): Running the grading tool
https://youtu.be/370xJbkNPLI

# Other Links
Repository: https://github.com/AdamSwenson/CanvasHacks
Issues / requests: https://github.com/AdamSwenson/CanvasHacks/issues

# Notes

    * Only works for Assignments, not Quizzes

    * I do have other tools for quiz-type things, but they are set up for my idiosyncratic uses.

    * Notebooks on the master branch are generic versions. (They are also old, I’m working on getting them to work with the newer internals) 

    * Newest semi-stable version is on the dev branch. None of this is documented, still for my own (very) idiosyncratic uses. Not for the faint of heart or those unfamiliar with python.

    * Feel free to make requests and report problems via the issues/requests link above. Please understand that I cannot promise much customer service.
 
# Limitations of current version

    * Works fine on text entry box and text files (.txt, .rtf).
    * Word documents (.doc, .docx) are okay; some issues with .docx
    * Some pdfs will work; no error messages to tell you when one didn't .
  
# Things which exist on dev version
    
    * File based configuration (no need to paste the token and section ids)
    
    * Penalties for late submissions

    * Other presumptive grading methods: minimum word count, keyword use, machine-learning based (in development)

    * Storage of downloaded assignments

    * Basic text analytics: word clouds, ngrams, likelihood ratios
 
