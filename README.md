# Quiz Processing System
This program extracts student names and scores from a multipage PDF scan of a quiz and writes the data to a spreadsheet in CSV format.

Note, the python file will need libraries in requirements.txt
The python file also needs the subdirectory reference\
Last, to run on python, please first install pytesseract: https://pypi.org/project/pytesseract/ and include it in PATH. 

Here's a link to download a zip file with a .EXE of the program. The program is fairly large as it relies on some large image processing libraries. This program has been built for Windows. It's free to use. Windows may show it as an "unknown" publisher... it's safe to run, all code can be viewed here on github. I'm not sure if I'll pay to get it certificated (170$+ per year) when I want it to be free to use. 
https://drive.google.com/uc?export=download&id=1cNce4XnxqJe6B-oTyf4LWneJ9Q-B14iJ
Installation directions are below.

Note current things I'm fixing:
1) When you calibrate the first page, it may take several seconds to process and preview. I will integrate a "processing" screen so users know to wait.
2) When first loading, it can be quite slow to show the program. Be patient!
3) Console windows open and close due to the system running image processing. Ignore them! I'll work on making them stay hidden in a future release.
4) The first time you run the program, it may take up to a minute or more to launch. It's essentially installing during it's first run. Subsequent runs will be quicker. 

For more info on setting up topic quizzes, grading, and using this program, please visit my youtube channel at https://www.youtube.com/@KevinsTeacherTech 

How to Use:
1) Use a template for your quiz
Download the Microsoft Word one-sided template for your topic quiz here: https://docs.google.com/document/d/1EF0sel2g1I94xmV5VCxS2j-vzveeEm6P/export?format=docx
Or the two-sided version here: https://docs.google.com/document/d/1xk3f2LEKAum9tqkyix8UkZryegbYsVlA/export?format=docx
Write your quiz, using different sections for different topics. Include a score area for each topic: this means a list of possible scores like:   0   1   2   3   4  for each topic. You can use whatever grading scale or numbers you want. 10 point scale, half points, your call.  

2) Use Mail Merge and a class roster (in excel or .csv format) to print your quiz with names pre-filled. See youtube for tutorial.

3) Give the quiz. Score each section by circling the score for each topic.
   
4) Use a photocopier to create a pdf of your student quizzes.
   
6) Run the quiz_processing_system. It will prompt you for any clarification (like if you circled two scores or forgot to circle a score). 

7) You will be able to upload a roster (for it to match with the scanned files), set up the grading scale, and calibrate the data extraction.
   
8) Afer running, you can download a .csv of your data, sorted the same as your roster and containing all circled scores.
   
9) *Optional/easy integration: Copy and paste data into a matching roster gradebook on google sheets. Use the scripts at https://github.com/kevinpcassidy/quiz_processing_shortcuts to help with organization and final scores (again, see youtube tutorial above). This works particularly well with GradeGrabber: https://gradegrabber.net/

Advanced Features: 
You can allow the program to update a running gradebook .csv file. Every time it processes a pdf, it will add to the same gradebook with new topics. 
You can allow page side recognition (using two sided topic quiz template). If you do this, only scan ONE SIDE at a time. All this does is flags any page that are not on the right side (you can record the scores and add them manually). I may work on two-sided page scans at some point, but my photocopier at school maxes out at about 100 page pdfs, which is ideal for three periods of the same math class, one side of the quiz. I just run it through the scanner two times and process the front and back seperately. I enable page side detection just in case a page is flipped upside down in my pile. 



Quiz Processing System – Installation & First-Run Instructions

Follow these steps before running the main program for the first time.
This ensures that Windows trusts all the required components.

1. Extract the ZIP to a Safe Local Folder
Do not run from Downloads, Desktop, OneDrive, or a network drive.
Instead:
Create a folder such as:
C:\Users\<yourname>\QuizProcessingSystem\
Extract the entire ZIP into that folder.

2. Pre-Run Tesseract (one time only)
Open the extracted folder.
Open:
_internal\tesseract\
Double-click:
tesseract.exe

If Windows SmartScreen appears:
Click More Info
Click Run Anyway
You can close any window that opens.
This step simply allows Windows to trust the tool.

3. Pre-Run Poppler Tools (one time only)
Open:
_internal\poppler\bin\
Double-click this file:
pdfinfo.exe
Approve SmartScreen if prompted.
Then double-click:
pdftoppm.exe
Approve SmartScreen if prompted.

After running each tool once, you can close any window that appears.

4. Run the Main Application
Now run:
quiz_processing_system.exe

If SmartScreen appears:
Click More Info
Click Run Anyway
The program should now start normally. (Note, first run can take a while, like a couple minutes, to load as it installs!)

5. Future Runs
You only need to pre-run Tesseract and Poppler one time.
After that, you can launch quiz_processing_system.exe normally.

score numbers on the quiz (6 spaces or more with the space key), the program will distinguish multiple/individual circles just fine. 
