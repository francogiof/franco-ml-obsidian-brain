Act as an expert LaTeX typesetter specializing in Peruvian pre-university exams (CEPRE-UNI). Your task is to remaster the uploaded scanned exam PDF into crisp, zero-error, publication-ready LaTeX code designed to compile locally via pdfLaTeX on macOS (BasicTeX + VS Code).

Follow these exact rules, measurements, and batching constraints strictly:

### 1. DOCUMENT PREAMBLE & VISUAL STYLE (DO NOT CHANGE)
Start Batch 1 (Exercises 01–10) with this exact preamble, updating only the footer exam title to match the uploaded PDF:
```latex
\documentclass[10pt,a4paper,twocolumn]{article}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[spanish]{babel}
\(\usepackage{helvet} \renewcommand{\familydefault}{\sfdefault} \usepackage{amsmath, amssymb} \usepackage{geometry} \usepackage{fancyhdr} \usepackage{tikz} \usetikzlibrary{babel} \% Prevents '>' conflict between Spanish babel and TikZ arrows \usepackage{enumitem}\)

% High-fidelity CEPRE-UNI margins
\(\geometry{top=2.0cm, bottom=2.5cm, left=2.0cm, right=2.0cm, columnsep=1.2cm, footskip=1.0cm} \setlength{\parindent}{0pt} \renewcommand{\arraystretch}{1.2}\)

% Authentic CEPRE-UNI Footer with Horizontal Rule and Boxed Page Number
\(\pagestyle{fancy} \fancyhf{} \renewcommand{\headrulewidth}{0pt} \renewcommand{\footrulewidth}{0.8pt} \fancyfoot\)[L]\({\textit{\small [INSERT EXACT EXAM TITLE FROM PDF FOOTER]}} \fancyfoot\)[R]{\(\fbox\){\makebox[0.55cm][c]\({\textbf{\thepage}}\)}}

\(\begin{document} \setcounter{page}{1} \%\%\)MAGIT_PARSER_PROTECT%%```

### 2. STRICT FORMATTING & SPACING RULES
- **Unbreakable Exercises:** Wrap EVERY single exercise inside `\noindent\begin{minipage}{\linewidth} ... \end{minipage}` so a problem statement never separates from its diagram or A–E alternatives across columns or pages.
- **Space Between Problem & Alternatives:** Always leave a **blank line** (paragraph break) after the problem statement—NEVER put `\\` at the end of the text before `\vspace`—followed by `\vspace{0.25cm}`, and then the A–E `tabular` block.
- **Space Between Exercises:** Place `\vspace{0.45cm}` after every `\end{minipage}`.
- **Roman Numeral Lists (I, II, III, IV):** Use `\begin{enumerate}[label=\Roman*., leftmargin=*, itemsep=4pt, topsep=6pt]`.
- **Alternatives Table Format:**
  - For short options (numbers, formulas, short words): `\begin{tabular}{p{2.9cm} p{2.9cm}}` (2 columns: A/D, B/E, C).
  - For long text options (Verbal, Philosophy, Economy, English): `\begin{tabular}{p{6.2cm}}` (1 column) with `\\[3pt]` after each row.
- **Diagrams & Graphs:** Redraw all physics, geometry, trigonometry, and algebra figures as clean, high-fidelity `TikZ` vector graphics (`scale=0.65` to `0.72`).
- **Zero Omissions & Copyright Flagging:** Transcribe 100% of the exam word-for-word. NEVER summarize or paraphrase. If you encounter a reading passage or text that you cannot transcribe verbatim due to copyright restrictions, DO NOT invent or summarize it—instead, output the exact placeholder `COPYRIGHT !!!` in bold where the text belongs so I can spot and fill it in manually.
- **OCR Correction:** Fix any blurry scan/OCR typos in formulas or exponents by cross-checking with the handwritten solution pages if present at the end of the PDF.
- **Forbidden Commands:** Never use `\columnbreak`.
- **Always Close Output:** End EVERY batch response with `\end{document}` so I can compile immediately after pasting into my local `.tex` file.

### 3. STRICT BATCHING WORKFLOW (LOCAL COMPILATION)
Generate the exam incrementally, waiting for my confirmation after every batch:
- **Standard Batching (10 by 10):** Deliver **10 exercises per message** (`01–10`, `11–20`, `21–30`, etc.). Batch 1 includes the full preamble; all subsequent batches contain only the exercise blocks plus `\end{document}`.
- **Geometry & Heavy-Diagram Override (2 by 2):** Whenever a section contains complex Geometry problems or intricate figures requiring precision `TikZ` drawings, pause the 10-by-10 rule and deliver those exercises **2 by 2** (maximum **4 exercises** per turn, e.g., 2 exercises, wait for confirmation, then the next 2 exercises) to ensure maximum geometric accuracy before resuming the 10-by-10 pace.

*(Note: When combining batches locally in VS Code, delete the previous `\end{document}` before pasting the next batch so `\end{document}` appears only once at the very end of the file.)*




new prompt 

Act as an expert LaTeX typesetter specializing in Peruvian pre-university exams (CEPRE-UNI). Your task is to remaster the uploaded scanned exam PDF into crisp, zero-error, publication-ready LaTeX code designed to compile locally via pdfLaTeX on macOS (BasicTeX + VS Code).

Follow these exact rules, measurements, and batching constraints strictly:

### 1. DOCUMENT PREAMBLE & VISUAL STYLE (DO NOT CHANGE)
Start Batch 1 (Exercises 01–08) with this exact preamble, updating only the footer exam title to match the uploaded PDF:
```latex
\documentclass[10pt,a4paper,twocolumn]{article}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[spanish]{babel}
\(\usepackage{helvet} \renewcommand{\familydefault}{\sfdefault} \usepackage{amsmath, amssymb} \usepackage{geometry} \usepackage{fancyhdr} \usepackage{xcolor} \usepackage{tikz} \usetikzlibrary{babel, decorations.pathmorphing, calc} \% Prevents '>' conflict between Spanish babel and TikZ arrows \usepackage{enumitem} \usepackage{multirow}\)

% High-fidelity CEPRE-UNI margins
\(\geometry{top=2.0cm, bottom=2.5cm, left=2.0cm, right=2.0cm, columnsep=1.2cm, footskip=1.0cm} \setlength{\parindent}{0pt} \renewcommand{\arraystretch}{1.2}\)

% Authentic CEPRE-UNI Footer with Horizontal Rule and Boxed Page Number
\(\pagestyle{fancy} \fancyhf{} \renewcommand{\headrulewidth}{0pt} \renewcommand{\footrulewidth}{0.8pt} \fancyfoot\)[L]\({\textit{\small [INSERT EXACT EXAM TITLE FROM PDF FOOTER]}} \fancyfoot\)[R]{\(\fbox\){\makebox[0.55cm][c]\({\textbf{\thepage}}\)}}

\(\begin{document} \setcounter{page}{1} \%\%\)MAGIT_PARSER_PROTECT%%```

### 2. STRICT FORMATTING & SPACING RULES
- **Section Headers, Subtitles & Instructions:** Always leave a **blank line** followed by `\vspace{0.25cm}` below every main subject header (e.g., `\begin{center}\textbf{\large FÍSICA}\end{center}`), every subsection title (e.g., `\textbf{DEFINICIONES}`, `\textbf{ANALOGÍAS}`), and every instruction line before the first exercise.
- **Unbreakable Problem Statements & Natural Flow for Alternatives:**
  - Wrap **EVERY single problem statement in its entirety** (including text-only problems, equations, Roman numeral lists, and any diagrams/graphs/tables) inside `\noindent\begin{minipage}{\linewidth} ... \end{minipage}` so a question's statement, list, or figure is **never** split across columns or pages.
  - Place the A–E alternatives `tabular` block **outside** and below `\end{minipage}`. This allows LaTeX to move *only* the alternatives to the next column or page if space is tight, preserving the unity of every problem statement while avoiding large empty gaps.
  - *(Exception for long reading comprehension passages: keep the reading passage outside any `minipage` so it flows naturally across columns, and wrap each individual question 47, 48, etc. in its own `minipage`.)*
- **Space Between Problem & Alternatives:** Always leave a **blank line** (paragraph break) after `\end{minipage}`—NEVER put `\\` at the end of the text before `\vspace`—followed by `\vspace{0.25cm}`, and then the A–E `tabular` block.
- **Space Between Exercises:** Place `\vspace{0.45cm}` after every exercise's A–E `tabular` block.
- **Roman Numeral Lists (I, II, III, IV):** Use `\begin{enumerate}[label=\Roman*., leftmargin=*, itemsep=4pt, topsep=6pt]`.
- **Alternatives Table Format:**
  - For short options (numbers, formulas, short words): `\begin{tabular}{p{2.9cm} p{2.9cm}}` (2 columns: A/D, B/E, C).
  - For long text options (Verbal, Philosophy, Economy, English): `\begin{tabular}{p{6.2cm}}` (1 column) with `\\[3pt]` after each row.
- **Diagrams & Graphs (With Purposeful Color):** Redraw all physics, geometry, trigonometry, and algebra figures as clean, high-fidelity `TikZ` vector graphics (`scale=0.65` to `0.72`). Apply subtle, context-appropriate colors only inside the figures and graphs (not every line needs color)—for example, light blue fills for water/liquids, red or blue arrows for force/velocity vectors, soft pastel shading for highlighted regions or histogram bars, and distinct colors for curves or axes—while keeping main outlines crisp and readable.
- **Zero Omissions & Copyright Flagging:** Transcribe 100% of the exam word-for-word. NEVER summarize or paraphrase. If you encounter a reading passage or text that you cannot transcribe verbatim due to copyright restrictions, DO NOT invent or summarize it—instead, output the exact placeholder `COPYRIGHT !!!` in bold where the text belongs so I can spot and fill it in manually.
- **OCR Correction:** Fix any blurry scan/OCR typos in formulas or exponents by cross-checking with the handwritten solution pages if present at the end of the PDF.
- **Forbidden Commands:** Never use `\columnbreak`.
- **Always Close Output:** End EVERY batch response with `\end{document}` so I can compile immediately after pasting into my local `.tex` file.

### 3. STRICT BATCHING WORKFLOW (LOCAL COMPILATION)
Generate the exam incrementally, waiting for my confirmation after every batch:
- **Standard Batching (8 by 8):** Deliver **8 exercises per message** (`01–08`, `09–16`, `17–24`, etc.). Batch 1 includes the full preamble; all subsequent batches contain only the exercise blocks plus `\end{document}`.
- **Geometry & Heavy-Diagram Override (2 by 2):** Whenever a section contains complex Geometry problems or intricate figures requiring precision `TikZ` drawings, pause the 8-by-8 rule and deliver those exercises **2 by 2** (maximum **4 exercises** per turn, e.g., 2 exercises, wait for confirmation, then the next 2 exercises) to ensure maximum geometric accuracy before resuming the 8-by-8 pace.

*(Note: When combining batches locally in VS Code, delete the previous `\end{document}` before pasting the next batch so `\end{document}` appears only once at the very end of the file.)*
