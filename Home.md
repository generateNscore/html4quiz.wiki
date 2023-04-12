# 1.  Getting started
This package helps you to generate a number of personalized question sheets in HTML files, which will be distributed over the network. Students will find answers to their questions and submit their text files with answers. Once the whole set of text files are arrived, this package helps you to score them at once.

## A. Start with a QG
QG stands for Question Group

<ul><li>Start a new python file, provided that package, htmlfilesforquiz, is already installed, and copy the script below to it and save the file.</li>

```python
import htmlfilesforquiz as hf4q

QGs = []
Q = ['Submit the sum of the two integers {%vA%} and {%vB%}.',
   'Subtract {%vA%} from {%vB%} and submit your answer.']

A = '''data=[]
vA=random.randint(10,30)
vB=random.randint(10,30)
answer=[vA+vB, vB-vA]'''

QGs.append([Q, A, ('chap1', 'qg1'), 'short'])

flagPreview = True
flagChoice = False
flagShuffling = False
figures = {}
STDs = {'12345678': 'abc def'}

a = hf4q.work('checkups1', 'Testing', STDs, QGs, flagPreview, flagChoice, flagShuffling)
hf4q.mkHTMLs(a, figures)
```

<ul><li>If you run the python file, a webpage will be opened as:</li>
<img src="https://github.com/generateNscore/htmlfilesforquiz/blob/main/img/ex1-1.png">
<br>
<li>If it is the first time you work with Python, please stick to what is shown.</li>
<li>If you know some Python, you can recognize some variables and values associated with them.</li>
<br>
<li>The webpage shown above is an example of question sheet in HTML.</li>
<ul><li>Because we have only one student and one question group (QG), we have one link in the HTML file, "index.html".</li>
<li>The QG consists of 2 questions and we have 2 buttons of "Q-1" and "Q-2", as shown below, if you click the link.</li>
<li>The 2 questions also corresponds to the 2 item in variable, answer.</li></ul>
<img src="https://github.com/generateNscore/htmlfilesforquiz/blob/main/img/ex1-2.png">
<br>
<ul><li>The actual question displayed as an webpage above can be identified as the first string element of the variable Q of the first element of QGs, with the strings "&#123;&#37;vA&#37;&#125;" and "&#123;&#37;vB&#37;&#125;" being replaced with 18 and 11, respectively.</li>
<li>The replacement was executed according to the code provided as a string of variable A.</li>
<br>
<li><strong>This is the key mechanism of the heart of this package.</strong></li></ul>
<br>
<li>If the value for the variable flagChoice is changed to True as:</li>

```python
flagChoice = True
```

<ul><li>The question turns into a multiple-choices question with the choices randomly chosen, as:</li>
<img src="https://github.com/generateNscore/htmlfilesforquiz/blob/main/img/ex1-3.png">
<br>
<li><strong>This is another key mechanism of the heart of this package.</strong></li></ul>
<br>

## B. Get a list of students from a csv file
<ul>
<li>In order to get the list of students, you need to prepare a csv file with at least 2 columns of names and identification numbers.</li>
<li>The order of the 2 columns is not important.</li>
<li>If you prefer Microsoft Excel file, instead of csv, you can do so easily with a help from internet.</li>
<ul><li>You need to install one of many Python packages, for example openpyxl, to do so, which will not be discussed in the document.</li></ul>
<li>The value of STDs is a dictionary object the identification numbers as keys and names as corresponding values, both being strings.</li>
<li>The script below is all you need.</li>

```python
STDs=hf4q._common.getStudList([csv file name], [identification heading], [name heading])
```

<ul><li>Do not forget the underscore (_) in front of word "common".</li>
<ul><li>The method function is hidden and it cannot be called without the underscore.</li></ul>
<li>The function getStudList requires 3 input arguments, csv file name, identification heading, and name heading, all being strings.</li>
<li>You must provide all 3 items to proceed smoothly.</li></ul>
<br>
<ul><li>In order to consider further, it would be better to have more QGs than 1.</li>
<li>More QGs can be easily done.</li>
<ul><li>Use your creativity to make more QGs and append them to the variable QGs as:</li></ul>

```python

# Q = [...]
# A = "..."
QGs.append([Q, A, ('????', '???'), 'short'])

```

<ul><li>Since you have more QGs than 1, you have an option to generate question sheets, whether every question sheet is in the same order or they are shuffled.</li>
<li>The flag, flagShuffling, does the job right; True for shuffling and False for same order.</li>
<li>Try them to feel the difference.</li></ul>
<br>

## C. Save the work

<ul><li>Concluding this section requires one last item.</li>
<ul><li>It is to save something important.</li>
<li>The HTML files for the list of students are already saved in the folder with the designated name.</li>
<li>Information to be saved further is the answers to all question sheets in a text file in the designated folder.</li>
<ul><li>The name of the text files will be the first string argument passed to the instance of the class, work.</li>
<li>At the end of the name, extra string, "Answers" will be attached without any spaces before extension.</li>
<li>For example, the name of the text file will be "checkups1Answers.txt" for the first string argument being "checkups1".</li></ul>
<li>In addition to the answers, a pickle file will be saved at the same time.</li>
<ul><li>The name of the pickle file will be the first string argument mentioned above and followed by a string "Work" without any spaces before extension.</li>
<li>For example, the name of the pickle file will be "checkups1Work.pickle" for the same example.</li></ul>
<li>The pickle file will be used when the text files with student's answers are ready for scoring.</li>
<li>To save them, you need one line of script at the end of code as:</li>

```python

a.saveWork()

```

<ul><li>In the script above, the alphabet "a" is the name of the variable we used previously as an instance of class, work.</li>
<ul><li>If you want to change it, change them accordingly from the beginning.</li></ul>
<li>The script above means that the method saveWork(), which is part of package, is called to do the job.</li>
<li>Before jump to save the work, there is one last flag to be discussed.</li>
<li>It is about the variable, flagPreview.</li>
<li>In the previous script, the variable was set True.</li>
<ul><li>With the value of True for flagPreview, an error message will appear, because there is nothing to be saved.</li></ul>
<li>Saving the work means that a set of question sheets in HTML files is generated and saved, this is the way the package was made.</li>
</ul></ul>

## D. How to save answers to a file

<ul><li>When each question sheet in a HTML file is opened, a few parts can be identified as 2 parts; bottom part being the question itself and top part being the title indicating the student identification number, a combination of a <img src="https://github.com/generateNscore/htmlfilesforquiz/blob/main/img/save.png"> and a text area for answers, and a series of buttons <img src="https://github.com/generateNscore/htmlfilesforquiz/blob/main/img/question.png"> for questions.</li>
<li>As each question button is clicked, the corresponding question will be displayed.</li>
<li>For multiple choice questions, user simply click the choice then the corresponding choice number will be entered in the text area.</li>
<ul><li>Clicking different choice changes the choice number accordingly in the text area.</li>
<li>Choice numbers can be manually and directly edited to the text area.</li></ul>
<li>For short-answer questions, answer must be manually and directly edited to the text area or edited to a downloaded file later.</li>
<li>If the "orange" button is clicked, a file will be "downloaded" to local drive, usually "download" folder.</li>
<li>Files can be downloaded as many times as they want.</li>
<li>"downloaded" files are already named accordingly by student identification number.</li>
<li>The number of downloaded will be added to the file name.</li>
<li>The files can also be edited as students wish with any text file editor.</li>
</ul>


## E. Score the answers

<ul><li>Scoring the answers is very simple task with entering a few string and a few key-strokes.</li>
<li>To demonstrate it, we need a set of text files, yes text files, of the answers student submitted over the network.</li>
<li>Generating text files is also easy, you simply pretend as students to answer questions for a few students and save them to text files, which are all identified in names with students identification numbers.</li>
<li>Save the text files in a folder with any name you want, for example, "checkups1_text".</li>
<li>Open a new Python file, copy the script below to ti, change some strings accordingly, and run it.</li>
<li>It seems nothing happens apparently.</li>


```python
import hf4q

a=hf4q.scoreAnswerFiles('checkups1/checkups1Work.pickle', 'checkups1_text')
a.scoreThem()
a.saveResults()

```
<ul>
<li>Go to the folder of "checkups1_text", where all students text files are saved.</li>
<li>A new text file with a name of "checkups1Score.txt" and a csv file with the same name with "csv" extension will be found.</li>
</ul>

## F. Distribute question sheets

<ul><li>Nowadays, many schools have one of many available learning management systems and it is good place to use to distribute the question sheets over the network.</li>
<li>However, if it is not available to you, one of best solutions is to join <a href="https://github.com/">GitHub</a> and use the site to distribute them.</li>
<li>One of many advantages they provide is the easiness to upload files.</li>
<li>The software, <a href="https://desktop.github.com/">GitHub Desktop</a>, helps you do do so.</li>
</ul>
<br>

## G. Collecting answer files

<ul><li>If learning management system is available, it is the best place to guide students to submit to.</li>
<li>If it is not available, a few solutions are possible.</li>
<li>One is to use Dropbox, I personally recommend strongly for the sake of easiness.</li>
<ul><li>Just make one sharing folder and share it with students.</li>
<li>Because every question sheet is different, it is not a problem the answer files is open to a whole class.</li></ul>
<li>Another solution might be the Google drive, I have not used it fully but I know it is possible.</li></ul>
<br>
<ul><li><a href="#1--getting-started">1.  Getting started</a></li>
<li><a href="#2-specifying-method-of-converting-a-short-answer-to-a-set-of-choices">2. Specifying method of converting a short-answer to a set of choices</a></li>
<li><a href="#3-multiple-choice-questions">3. Multiple-choice questions:</a></li>
<li><a href="#4-adding-a-mathematical-expression-to-question-text">4. Adding a mathematical expression to question text</a></li>
<li><a href="#5-making-choices-with-equations">5. Making choices with equations</a></li>
<li><a href="#6-adding-a-figure-to-question">6. Adding a figure to question</a></li>
<li><a href="#7-adding-a-personalized-figure-to-questions">7. Adding a personalized figure to questions</a></li>
<li><a href="#8-adding-figures-in-choices">8. Adding figures in choices</a></li>
<li><a href="#9-using-user-defined-functions">9. Using user defined functions</a></li></ul>
<br>

## H. Download Json file of Javascript code for figure contents

After some trials, the procedure to upload/download Javascript codes for figures has been finalized.
<ul><li>All Javascript scripts will be uploaded to a <a href="https://github.com/generateNscore/htmlfilesforquiz/tree/main/JS">folder</a> with names corresponding to variable names.</li>
<li>The scripts are saved in JSON files, not Python files.</li>
<li>The following python script can be used to download Json file and to get the Javascript code, </li>
<ul><li>For example, to download the Javascript script of "clock",</li>

```python

figures = {'clock': hf4q._common.getFigure('clock')}

```

</ul>
<ul><li>Alternatively, the following python script will get you the Javascript of "clock" in json file:</li>

```python

import json
from urllib.request import urlopen

url = 'https://generateNscore.github.io/htmlfilesforquiz/JS/clock.json'
figures['clock'] = json.loads(urlopen(url).read())

```

</ul></ul>


# 2. Specifying method of converting a short-answer to a set of choices
This package was originally developed for short-answer questions and several mechanisms were added to convert a number to a set of choices.
<ul><li>Unless you make a script for a set of choices, you can enjoy the mechanisms to convert questions by changing the flag, flagChoice, from False to True.</li>
<li>To get the list of mechanisms, run the script below in Shell:</li></ul>

```python
hf4q.makeChoices.fns

```

<ul><li>The results are:</li></ul>

```python
['variation0', 'variation2', 'variation0_int', 'variation0_int_2', 'variation0_int_2Add', 'variation0_int_3Add', 'variation0_int_5Add']

```

<ul><li>Before selecting various number choices, the value to be used is rounded off to a value having only 3 most significant digits.</li>
<ul><li>Examples are 123000 for 123333 and 0.0123 for 0.01233333.</li>
<li>The actual performance can be confirmed by a script below:</li></ul>

```python

hf4q._common.round2MSF(123456.7890123) # 123000

```

<ul><li>For floating numbers,</li>
<ul><li>Then one of 2 tracks is randomly selected.</li>
<li>One track is to change the digits randomly, via 'variation0', and the other is to multiply or to divide by 10, via 'variation2'.</li></ul>
<li>For integers,</li>
<ul><li>'variation0_int': each digit of the most significant 3 digits is randomly changed.</li>
<li>'variation0_int_2': integer is varied by either multiplied by 2 or divided by 2 randomly.</li>
<li>'variation0_int_2Add': integer is varied by either adding or subtracting even numbers randomly.</li>
<li>'variation0_int_3Add': integer is varied by either adding or subtracting a multiplication of 3 randomly.</li>
<li>'variation0_int_3Add': integer is varied by either adding or subtracting a multiplication of 5 randomly.</li>
</ul>

<ul><li>To specify a method, among the methods listed above, the answer must be ...</li></ul>

```python

answer=[{'choices':None, 'ans':vA+vB, 'fn': 'variation0_int'}]

```
<ul><li>Yes, the answer must be a dictionary type, instead of a number object.</li>
<li>The dictionary object is much similar to the one that will be discussed for multiple-choice questions next.</li>
<li>There are 3 keys, 'choices', 'ans', and 'fn'.</li>
<ul><li>The value for the key '<strong>choices</strong>' should be None.</li>
<li>The value for the key '<strong>ans</strong>' is much similar to one we have been used so far.</li>
<li>The value for the key '<strong>fn</strong>' is one of the methods listed above.</li>
</ul></ul>
<br>
<ul><li><a href="#1--getting-started">1.  Getting started</a></li>
<li><a href="#2-specifying-method-of-converting-a-short-answer-to-a-set-of-choices">2. Specifying method of converting a short-answer to a set of choices</a></li>
<li><a href="#3-multiple-choice-questions">3. Multiple-choice questions:</a></li>
<li><a href="#4-adding-a-mathematical-expression-to-question-text">4. Adding a mathematical expression to question text</a></li>
<li><a href="#5-making-choices-with-equations">5. Making choices with equations</a></li>
<li><a href="#6-adding-a-figure-to-question">6. Adding a figure to question</a></li>
<li><a href="#7-adding-a-personalized-figure-to-questions">7. Adding a personalized figure to questions</a></li>
<li><a href="#8-adding-figures-in-choices">8. Adding figures in choices</a></li>
<li><a href="#9-using-user-defined-functions">9. Using user defined functions</a></li></ul>
<br>

# 3. Multiple-choice questions:
So far every question mentioned above requires an answer in a number, either integer or floating number. If the flagChoice sets True, then the package calls one of prepared methods to generate randomly chosen a set of choices. We can discuss how to specify a certain method later.
<ul><li>Sometimes, we want to use a set of special choices, such as equations, figures, or some other ways.</li>
<li>This section helps you to achieve what you want by using another <strong>key mechanism</strong>.</li>

## Different <strong>type</strong> object for answer of mutliple-choice questions

<ul><li>So, you have a set of choices, either by editing scripts for those directly for the string of A or by using a user defined function (udf) in another file saved in the same folder.</li>
<li>Here is an example for the case.</li>

```python
Q = ['Submit the sum of the two integers {%vA%} and {%vB%}.',
   'Subtract {%vA%} from {%vB%} and submit your answer.']

A='''data=[]
choices=[(random.randint(10,30), random.randint(10,30)) for _ in range(10)]
choice=random.choice(range(len(choices)))
ans=choices[choice]
vA, vB = ans
answer=[{'choices': [a+b for a, b in choices], 'ans': vA+vB}, {'choices': [b-a for a, b in choices], 'ans': vB-vA}]'''

QGs.append([Q, A, ('chap3', 'choices'), 'short'])
```

<ul><li>Can you see the difference between the scripts in the previous example and those above?</li>
<li>They are exactly equal.</li>
<li>The only difference in recent script is the choices that are provided to begin with./li>
<li>The choices are prepared in the values of the variable, choices.</li>
<li>Now, the questions in this QG are not short-answer questions but multiple-choices questions.</li>
<li>As you can see them in the script above, answer must be a dictionary object with 2 specific keys, "choices" and "ans", with corresponding values.</li>
<li>As the name of keys and values literally, the value of "choices" is a list of choices to be used to select from and the value of "ans" is the correct answer among the choices.</li>
<li>The key mechanism randomly shuffles choices before selection and it even discard the correct answer to make question without answer.</li>
<li>Among 2 questions in the current QG, one can be remained as it is and the other can be what it was.</li></ul>

<br>
<ul><li><a href="#1--getting-started">1.  Getting started</a></li>
<li><a href="#2-specifying-method-of-converting-a-short-answer-to-a-set-of-choices">2. Specifying method of converting a short-answer to a set of choices</a></li>
<li><a href="#3-multiple-choice-questions">3. Multiple-choice questions:</a></li>
<li><a href="#4-adding-a-mathematical-expression-to-question-text">4. Adding a mathematical expression to question text</a></li>
<li><a href="#5-making-choices-with-equations">5. Making choices with equations</a></li>
<li><a href="#6-adding-a-figure-to-question">6. Adding a figure to question</a></li>
<li><a href="#7-adding-a-personalized-figure-to-questions">7. Adding a personalized figure to questions</a></li>
<li><a href="#8-adding-figures-in-choices">8. Adding figures in choices</a></li>
<li><a href="#9-using-user-defined-functions">9. Using user defined functions</a></li></ul>
<br>

# 4. Adding a mathematical expression to question text
A mathematical expression can be inserted into question. The string, Latex expression, enclosed by a pair of tags of "EQ%" and "%EQ" is sent to http://latex.codecogs.com to get an image of the expression.
<ul><li>The Latex expression must follow all syntax of Latex, or error messages will occur.</li>

```python

Q=['Submit the greater of the two roots of the following quadratic equation:<br>{%eq%}',
   'Submit the smaller of the two roots of the following quadratic equation:<br>{%eq%}']

A='''data=[]
vRoot1=random.choice([-9,-8,-7,-6,-5,-4,-3,-2,-1, 1, 2, 3, 4, 5, 6, 7, 8, 9])
vRoot2=random.choice([-9,-8,-7,-6,-5,-4,-3,-2,-1, 1, 2, 3, 4, 5, 6, 7, 8, 9])

term1=lambda v: '+ x' if v==1 else '- x' if v==-1 else f'+ {v}x' if v>0 else f'- {-v}x' if v<0 else ''
term2=lambda v: f'+ {v}' if v>0 else f'- {-v}' if v<0 else ''

eq = f'EQ% x^2 {term1(vRoot1+vRoot2)} {term2(vRoot1*vRoot2)} %EQ'
answer=[max(vRoot1, vRoot2), min(vRoot1, vRoot2)]'''

QG = [Q, A, ('chap10', 'qg1'), 'short']

```

<li>The question with a mathematical expression is shown below:</li>
<img src="https://github.com/generateNscore/htmlfilesforquiz/blob/main/img/ex2-1.png">
<br>
<ul><li><a href="#1--getting-started">1.  Getting started</a></li>
<li><a href="#2-specifying-method-of-converting-a-short-answer-to-a-set-of-choices">2. Specifying method of converting a short-answer to a set of choices</a></li>
<li><a href="#3-multiple-choice-questions">3. Multiple-choice questions:</a></li>
<li><a href="#4-adding-a-mathematical-expression-to-question-text">4. Adding a mathematical expression to question text</a></li>
<li><a href="#5-making-choices-with-equations">5. Making choices with equations</a></li>
<li><a href="#6-adding-a-figure-to-question">6. Adding a figure to question</a></li>
<li><a href="#7-adding-a-personalized-figure-to-questions">7. Adding a personalized figure to questions</a></li>
<li><a href="#8-adding-figures-in-choices">8. Adding figures in choices</a></li>
<li><a href="#9-using-user-defined-functions">9. Using user defined functions</a></li></ul>
<br>

# 5. Making choices with equations
Choices with equation is not a hard task. All you need to do is to make choices with latex expression enclosed by the pair of tags described above.
<ul><li>One example is given below:</li>

```python

Q=['What function has roots of {%ansV[0]%} and {%ansV[1]%}?']

A='''data=[]
roots=[(random.choice([-4, -3,-2,-1, 0, 1, 2, 3, 4]), random.choice([-4, -3,-2,-1, 0, 1, 2, 3, 4])) for _ in range(10)]
indx=random.choice(range(len(roots)))
ansV=roots[indx]

term1=lambda v: '+ x' if v==1 else '- x' if v==-1 else f'+ {v}x' if v>0 else f'- {-v}x' if v<0 else ''
term2=lambda v: f'+ {v}' if v>0 else f'- {-v}' if v<0 else ''

eqs = []
for r1, r2 in roots: eqs.append(f'EQ% x^2 {term1(r1+r2)} {term2(r1*r2)} %EQ')

answer=[{'choices':eqs, 'ans':eqs[indx]}]'''

```

<li>The question with choices with equations is shown below:</li>
<img src="https://github.com/generateNscore/htmlfilesforquiz/blob/main/img/ex2-2.png">
<br>
<ul><li><a href="#1--getting-started">1.  Getting started</a></li>
<li><a href="#2-specifying-method-of-converting-a-short-answer-to-a-set-of-choices">2. Specifying method of converting a short-answer to a set of choices</a></li>
<li><a href="#3-multiple-choice-questions">3. Multiple-choice questions:</a></li>
<li><a href="#4-adding-a-mathematical-expression-to-question-text">4. Adding a mathematical expression to question text</a></li>
<li><a href="#5-making-choices-with-equations">5. Making choices with equations</a></li>
<li><a href="#6-adding-a-figure-to-question">6. Adding a figure to question</a></li>
<li><a href="#7-adding-a-personalized-figure-to-questions">7. Adding a personalized figure to questions</a></li>
<li><a href="#8-adding-figures-in-choices">8. Adding figures in choices</a></li>
<li><a href="#9-using-user-defined-functions">9. Using user defined functions</a></li></ul>
<br>



# 6. Adding a figure to question
Just consider a case that question has a figure fixed, like an image.
<ul><li>An image can be used as a figure</li>
<ul><li>The image must be converted to a certain format.</li>
<li>Although it is possible, we are not going to consider this possibility for a while.</li></ul>
<li>Instead, the package is limited to figures that are generated by a Javascript script that is provided as well as other parameters</li>
</ul>
<ul><li>Here is an example python script:</li>

```python

clock='''var argsFromMain=null;function init(prms) {argsFromMain=prms;}//init();
if (argsFromMain == null) {argsFromMain=[300, 10, 10];}const width= argsFromMain[0];cnvs.width=width;cnvs.height=width;ctx.clearRect(0,0, cnvs.width, cnvs.height);var radius = width/2;ctx.translate(radius, radius);radius = radius * 0.90;
function drawFace(ctx, radius) {  ctx.beginPath();  ctx.arc(0, 0, radius, 0, 2*Math.PI);  ctx.fillStyle = "white";  ctx.fill();  ctx.strokeStyle = "black";  ctx.stroke();}function drawNumbers(ctx, radius) {  var ang;  var num;  ctx.font = radius*0.15 + "px arial";  ctx.textBaseline="middle";  ctx.fillStyle = "black";  ctx.textAlign="center";  for(num = 1; num < 13; num++){    ang = num * Math.PI / 6;    ctx.rotate(ang);    ctx.translate(0, -radius*0.85);    ctx.rotate(-ang);    ctx.fillText(num.toString(), 0, 0);    ctx.rotate(ang);    ctx.translate(0, radius*0.85);    ctx.rotate(-ang);  }}
function drawHand(ctx, pos, length, width) {    ctx.beginPath();    ctx.lineWidth = width;    ctx.lineCap = "round";    ctx.moveTo(0, 0);    ctx.rotate(pos);    ctx.lineTo(0,-length);    ctx.stroke();    ctx.rotate(-pos);}
drawFace(ctx, radius);drawNumbers(ctx, radius);var hour=argsFromMain[1];var minute=argsFromMain[2];hour=hour%12;hour=hour*Math.PI/6 + minute*Math.PI/(6*60);drawHand(ctx, hour, radius*0.5, radius*0.04);minute=(minute*Math.PI/30);drawHand(ctx, minute, radius*0.8, radius*0.02);'''

figures={'clock':clock}

Q=['What time is the clock shown below?figure(clock)']

A='''data=[]
times = [f'{random.choice(range(1,12))}:{random.choice(range(5,60,5))}' for _ in range(15)]
times.append('10:10')
ans = '10:10'
answer=[{'choices':times, 'ans':ans}]'''

QGs.append([Q, A, ('chap3', 'clock0'), 'short'])

```

<li>Several things are note_worthy.</li>
<ul><li>First of all, the Javascript script for the figure to be included should be available when the question is in use.</li>
<ul><li>Coding Javascript is beyond the scheme of this document.</li>
<li><strong>One warning</strong>: Please do not try to unfold the Javascript script, unless you know exactly what you are doing. Javascript does not care the indentation like Python. But there is some catches you should be aware, which is beyond the scheme.</li>
<li>Unfolded code can be found <a href="https://github.com/generateNscore/htmlfilesforquiz/blob/main/Examples/clock.py">here.</a></li></ul>
<li>Secondly, the variable that associated with the Javascript script must be included as an item of dictionary object, named in "figures", which has been empty up until now.</li>
<li>Thirdly, the format for including a figure is a string that starts with figure followed by the name of variable for the actual figure, for example "figure(clock)", as used in the script above.</li>
<li>Figures are always displayed at the end of the question text, as shown in the script above</li></ul>
<br>
<li>The multiple-choice question with a fixed figure is shown below:</li>
<img src="https://github.com/generateNscore/htmlfilesforquiz/blob/main/img/ex2-3.png"></ul>
<br>
<a href="#1--getting-started">1.  Getting started</a>

<br>
<ul><li><a href="#1--getting-started">1.  Getting started</a></li>
<li><a href="#2-specifying-method-of-converting-a-short-answer-to-a-set-of-choices">2. Specifying method of converting a short-answer to a set of choices</a></li>
<li><a href="#3-multiple-choice-questions">3. Multiple-choice questions:</a></li>
<li><a href="#4-adding-a-mathematical-expression-to-question-text">4. Adding a mathematical expression to question text</a></li>
<li><a href="#5-making-choices-with-equations">5. Making choices with equations</a></li>
<li><a href="#6-adding-a-figure-to-question">6. Adding a figure to question</a></li>
<li><a href="#7-adding-a-personalized-figure-to-questions">7. Adding a personalized figure to questions</a></li>
<li><a href="#8-adding-figures-in-choices">8. Adding figures in choices</a></li>
<li><a href="#9-using-user-defined-functions">9. Using user defined functions</a></li></ul>
<br>

# 7. Adding a personalized figure to questions
Although personalizing questions have pros and cons in many aspects, one thing clear to achieve is to have security while assessing learning performance.

<ul><li>The script below is almost the same as the previous script except a few lines.</li>
<ul><li>First of all, a string of "init({%prms%});" is added at the end of the question text.</li>
<li>Readers who have read so far will understand easily that the mechanism of the personalization is due to the usage of variable, "prms".</li>
<li>The semicolon symbol (;) must not be neglected. It is part of the format string to connect Python script to Javascript script which will use the value of the variable to draw a figure accordingly.</li>
<li>Secondly, the actual value for the variable, prms, has to be randomly assigned.</li>
<ul><li>A few lines at the end of the answer string is there for the just that purpose.</li>
<li>The first element of the variable prms, 300, is the pixel size to draw the figure with.</li></ul>

```python

Q=['What time is the clock shown below?figure(clock)init({%prms%});']

A='''data=[]
times = [f'{random.choice(range(1,12))}:{random.choice(range(5,60,5))}' for _ in range(15)]
ans=random.choice(times)
answer=[{'choices':times, 'ans':ans}]
vH, vM=[int(s) for s in ans.split(':')]
prms=[300, vH, vM]'''

QGs.append([Q, A, ('chap3', 'clock1'), 'short'])

```

<li>Readers can make own HTML file for the multiple-choice question with a personalized figure with the script above. Please try to see it by your self.</li>
<br>
<ul><li><a href="#1--getting-started">1.  Getting started</a></li>
<li><a href="#2-specifying-method-of-converting-a-short-answer-to-a-set-of-choices">2. Specifying method of converting a short-answer to a set of choices</a></li>
<li><a href="#3-multiple-choice-questions">3. Multiple-choice questions:</a></li>
<li><a href="#4-adding-a-mathematical-expression-to-question-text">4. Adding a mathematical expression to question text</a></li>
<li><a href="#5-making-choices-with-equations">5. Making choices with equations</a></li>
<li><a href="#6-adding-a-figure-to-question">6. Adding a figure to question</a></li>
<li><a href="#7-adding-a-personalized-figure-to-questions">7. Adding a personalized figure to questions</a></li>
<li><a href="#8-adding-figures-in-choices">8. Adding figures in choices</a></li>
<li><a href="#9-using-user-defined-functions">9. Using user defined functions</a></li></ul>
<br>


# 8. Adding figures in choices
<li>The image below is the result due to the script being followed.</li>
<li>Use the image to understand the script followed.</li>
<br>
<img src="https://github.com/generateNscore/htmlfilesforquiz/blob/main/img/ex2-4.png">

```python

Q=['What clock shows the time of {%ans%}?figure(clock)']

A='''data=[]
times = [f'{random.choice(range(1,12))}:{random.choice(range(5,60,5))}' for _ in range(15)]
indx=random.choice(range(len(times)))
ans=times[indx]
prms=[f'[200, {int(choice.split(":")[0])}, {int(choice.split(":")[1])}]' for choice in times]
answer=[{'choices':prms, 'ans':prms[indx], 'cols':prms}]'''

QGs.append([Q, A, ('chap3', 'clock2'), 'short'])

```

<ul><li>To achieve the layout as it is now, a few extra requirements in formatting string has been implemented as needed.</li>
<ul><li>First of all, to make figures in choices different from each other, the corresponding parameters to be conveyed to Javascript must be varied. That is why the variable, prms, is now a list of lists (it was a list of 3 integers).</li>
<li>Secondly, the variable, answer, has extra key-value item, and the key is "cols" with the value being the list of parameters, prms, which is the same as the value of the key "choices".</li>
<li>Lastly, the string of "figure(clock)" does not mean to intend to draw figure at the end of question text, but it means the Javascript for "clock" will be used in figures of choices.</li></ul></ul>

<br>
<ul><li><a href="#1--getting-started">1.  Getting started</a></li>
<li><a href="#2-specifying-method-of-converting-a-short-answer-to-a-set-of-choices">2. Specifying method of converting a short-answer to a set of choices</a></li>
<li><a href="#3-multiple-choice-questions">3. Multiple-choice questions:</a></li>
<li><a href="#4-adding-a-mathematical-expression-to-question-text">4. Adding a mathematical expression to question text</a></li>
<li><a href="#5-making-choices-with-equations">5. Making choices with equations</a></li>
<li><a href="#6-adding-a-figure-to-question">6. Adding a figure to question</a></li>
<li><a href="#7-adding-a-personalized-figure-to-questions">7. Adding a personalized figure to questions</a></li>
<li><a href="#8-adding-figures-in-choices">8. Adding figures in choices</a></li>
<li><a href="#9-using-user-defined-functions">9. Using user defined functions</a></li></ul>
<br>

# 9. Using user defined functions
You deserve a word, <strong>"Congrat!"</strong> if you read this far.
<ul><li>I think one of obstacles for user to use this package is the fear, such as "how can I code the answer in python?" or "how do I know if it works as expected without any errors?"</li>
<li>One cure for those fears is to use "User defined function" as it follows:</li>
<ul><li>Open another new Python file with any name you want (for example "userfunction.py" for explanation).</li>
<li>Save the file in the same folder that you use to generate question sheets.</li>
<li>In the file, create a function with a name you want (for example "func" for explanation).</li>
<ul><li>If you do not know how to create a function, do not worry and just copy script below.</li></ul>
<li>Save the file.</li>
<li>Can you recognize the contents of the function? It is the same script that we used in the very first example at the beginning of the documentation.</li>
<li>If you run this file, you will have a tuple of randomly chosen 2 integers.</li>
</ul>
<br>

```python

import random

def func(choices=None, ans=None):
    vA=random.randint(10,30)
    vB=random.randint(10,30)

    return vA, vB

if __name__ == '__main__':
    print(func())

```

<ul><li>Let us make another Python as usual with the script below</li>
<li>Python will read and execute the python file, userfunction.py automatically, when running the script below.</li>
<li>The result will be the exactly same as before.</li>
<br>

```python

Q = ['Submit the sum of the two integers {%vA%} and {%vB%}.',
   'Subtract {%vA%} from {%vB%} and submit your answer.']

A = '''data=[]
from userfunction import func
vA, vB = func()

answer=[vA+vB, vB-vA]'''

QGs.append([Q, A, ('chap1', 'qg1'), 'short'])

```

<ul><li>This script certainly reduces your fear on writing string for Answer</li>
<li>There is alternative way, too. But it is a bit complicate, thus I will put it off until when...</li></ul></ul>

<br>
<ul><li><a href="#1--getting-started">1.  Getting started</a></li>
<li><a href="#2-specifying-method-of-converting-a-short-answer-to-a-set-of-choices">2. Specifying method of converting a short-answer to a set of choices</a></li>
<li><a href="#3-multiple-choice-questions">3. Multiple-choice questions:</a></li>
<li><a href="#4-adding-a-mathematical-expression-to-question-text">4. Adding a mathematical expression to question text</a></li>
<li><a href="#5-making-choices-with-equations">5. Making choices with equations</a></li>
<li><a href="#6-adding-a-figure-to-question">6. Adding a figure to question</a></li>
<li><a href="#7-adding-a-personalized-figure-to-questions">7. Adding a personalized figure to questions</a></li>
<li><a href="#8-adding-figures-in-choices">8. Adding figures in choices</a></li>
<li><a href="#9-using-user-defined-functions">9. Using user defined functions</a></li></ul>
<br>


# 10. Using Python GUI
...  in progress ...
<br>
<br>

