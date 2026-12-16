# Conversation

First ask this - Explain 'x' in one sentence, plain English, no academic jargon. 
Then keep asking focused, to the point questions. short and precise means I expect your response to be within 3-5 sentences. you can go beyond 5 sentences if you think keeping within 5 sentences will result in missing valuable informations.

# Explain Pages

First, go through all the project files. Understand the context properly. 
Then explain page 5 - 9 of CSE752_W03_Lecture_Notes.pdf. 

How to explain concepts: 
Explanation should be easily understandable. 
Explain in plain English without academic or technical jargons. 
Assume you are explaining to an 8th grade student. 

How to explain equations: 
First, tell me what each symbol in the equation stands for.  
Then, explain what is the equation doing or saying overall. 
Under what conditions this equation hold? (Cover this if applicable)
What happens if variables go to 0, infinity or special values? (Cover this if applicable)


# Create a Latex File from above Conversation `BEGIN`

Create a Latex file from above conversation. Follow below rules to convert to latex:
1. Rephrase my messages to sound like title of a topic or subtopic. 
2. Rephrease your responses if required only. Otherwise keep as it is. 
3. As this is a conversation, discussed topics may not be organized topic by topic. When you create the latex file organize the conversation by topic. 
4. Do not write latex document setup code. 
5. Begin the latex file with \section{AE and VAE}. There should not be any other \section{}. 
   If you need to make any title or sub-title, use \subsection*{} or \subsubsection*{} or textbf{}

6. Keep the latex code minimal. Do not use any custom command. Do no use any colors, black and white only. Assume that the latex document setup code is following
```
\documentclass[12pt,a4paper]{article}
\usepackage[margin=0.5in]{geometry}
\usepackage{amsmath,amssymb,booktabs}
\usepackage{array}
\usepackage{graphicx}
\usepackage[expansion=false]{microtype}
\usepackage{parskip}
\usepackage{titlesec}
\usepackage{enumitem}
\usepackage{xcolor}
\usepackage[hidelinks]{hyperref} % load last so unnumbered sections get anchors

\setlength{\parindent}{0pt}
\setlength{\parskip}{0.55em}
\setcounter{secnumdepth}{0}

\title{CSE752: Deep Neural Networks}
\author{}
\date{}
\setcounter{tocdepth}{1}
\emergencystretch=3em
\begin{document}
\maketitle
\tableofcontents
\newpage

% ============================================================
contents
% ============================================================


\end{document}
```

# Create a Latex File from above Conversation `MIDDLE`

Create a Latex file from above conversation. Follow below rules to convert to latex:
1. Rephrase my messages to sound like title of a topic or subtopic. 
2. Rephrease your responses if required only. Otherwise keep as it is. 
3. As this is a conversation, discussed topics may not be organized topic by topic. When you create the latex file organize the conversation by topic. 
4. Do not write latex document setup code. 
5. There should not be any other \section{}. 
   If you need to make any title or sub-title, use \subsection*{} or \subsubsection*{} or textbf{}

6. Keep the latex code minimal. Do not use any custom command. Do no use any colors, black and white only. Assume that the latex document setup code is following
```
\documentclass[12pt,a4paper]{article}
\usepackage[margin=0.5in]{geometry}
\usepackage{amsmath,amssymb,booktabs}
\usepackage{array}
\usepackage{graphicx}
\usepackage[expansion=false]{microtype}
\usepackage{parskip}
\usepackage{titlesec}
\usepackage{enumitem}
\usepackage{xcolor}
\usepackage[hidelinks]{hyperref} % load last so unnumbered sections get anchors


\setlength{\parindent}{0pt}
\setlength{\parskip}{0.55em}
\setcounter{secnumdepth}{0}

\title{CSE752: Deep Neural Networks}
\author{}
\date{}
\setcounter{tocdepth}{1}
\emergencystretch=3em
\begin{document}
\maketitle
\tableofcontents
\newpage

% ============================================================
contents
% ============================================================


\end{document}
```