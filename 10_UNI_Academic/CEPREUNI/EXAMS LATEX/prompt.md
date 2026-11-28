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

\noindent\begin{minipage}{\linewidth}
\textbf{09.} Se hacen reaccionar $2\text{ moles}$ de $\text{CaCO}_3\text{(s)}$ con suficiente cantidad de $\text{HCl(ac)}$ para formar $\text{CaCl}_2\text{(ac)}$, $\text{CO}_2\text{(g)}$ y $\text{H}_2\text{O(v)}$. ¿Qué volumen (en L) de $\text{CO}_2\text{(g)}$, medido a condiciones normales, se formará?
$$R = 0,082\,\frac{\text{atm}\times\text{L}}{\text{mol}\times\text{K}}$$
\end{minipage}

\vspace{0.25cm}
\begin{tabular}{p{2.9cm} p{2.9cm}}
A) $11,2$ & D) $44,8$ \\
B) $22,4$ & E) $56,0$ \\
C) $33,6$ & \\
\end{tabular}

\vspace{0.45cm}

\noindent\begin{minipage}{\linewidth}
\textbf{10.} Los sólidos se pueden clasificar en dos categorías: amorfos y cristalinos. Al respecto, ¿cuáles de las siguientes proposiciones son correctas?
\begin{enumerate}[label=\Roman*., leftmargin=*, itemsep=4pt, topsep=6pt]
\item Los sólidos amorfos, como el vidrio común, no presentan un punto de fusión definido.
\item El cloruro de sodio ($\text{NaCl}$) es un sólido cristalino, por lo que presenta un punto de fusión variable.
\item En los sólidos iónicos, como el cloruro de sodio, se observa rigidez y los iones ocupan posiciones espaciales específicas.
\end{enumerate}
\end{minipage}

\vspace{0.25cm}
\begin{tabular}{p{2.9cm} p{2.9cm}}
A) VVV & D) FVF \\
B) VFV & E) FFF \\
C) FFV & \\
\end{tabular}

\vspace{0.45cm}

\noindent\begin{minipage}{\linewidth}
\textbf{11.} En relación a la viscosidad y tensión superficial de los líquidos, determine si es verdadera (V) o falsa (F) cada una de las siguientes proposiciones y señale la secuencia correcta:
\begin{enumerate}[label=\Roman*., leftmargin=*, itemsep=4pt, topsep=6pt]
\item La viscosidad del $\text{CH}_3\text{CH}_2\text{CH}_2\text{OH}$ (1-propanol) es mayor que la del $\text{CH}_2\text{OH}-\text{CHOH}-\text{CH}_2\text{OH}$ (glicerina).
\item La tensión superficial del $\text{C}_2\text{H}_5\text{OH}$ a $60^\circ\text{C}$ es mayor que a $20^\circ\text{C}$.
\item La viscosidad de los líquidos sólo depende del tamaño y forma de sus moléculas.
\end{enumerate}
\end{minipage}

\vspace{0.25cm}
\begin{tabular}{p{2.9cm} p{2.9cm}}
A) VVV & D) FVV \\
B) VFF & E) FFF \\
C) FVF & \\
\end{tabular}

\vspace{0.45cm}

\noindent\begin{minipage}{\linewidth}
\textbf{12.} Una muestra de un sólido metálico es calentada y su curva de calentamiento se muestra en la gráfica:

\vspace{0.2cm}
\begin{center}
\begin{tikzpicture}[scale=0.68]
% Ejes
\draw[->, thick] (0,0) -- (0,3.8) node[above] {\scriptsize $T(^\circ\text{C})$};
\draw[->, thick] (0,0) -- (5.6,0) node[right] {\scriptsize $t(\text{min})$};

% Etiquetas eje Y
\node[left] at (0,0.8) {\scriptsize $200$};
\node[left] at (0,1.6) {\scriptsize $400$};
\node[left] at (0,3.2) {\scriptsize $800$};

% Etiquetas eje X
\node[below] at (0.9,0) {\scriptsize $5$};
\node[below] at (2.3,0) {\scriptsize $15$};
\node[below] at (3.7,0) {\scriptsize $25$};

% Lineas punteadas de referencia
\draw[dashed, gray] (0,1.6) -- (0.9,1.6) -- (0.9,0);
\draw[dashed, gray] (2.3,1.6) -- (2.3,0);
\draw[dashed, gray] (0,3.2) -- (3.7,3.2) -- (3.7,0);

% Curva de calentamiento
\draw[very thick, red!75!black] (0,0.8) -- (0.9,1.6) -- (2.3,1.6) -- (3.7,3.2) -- (5.1,3.2);

% Puntos destacados
\fill[blue!80!black] (1.6,1.6) circle (0.07) node[above] {\scriptsize $A$};
\fill[blue!80!black] (2.3,1.6) circle (0.07) node[above] {\scriptsize $B$};
\fill[blue!80!black] (3.0,2.4) circle (0.07) node[left] {\scriptsize $X$};
\fill[blue!80!black] (3.7,3.2) circle (0.07) node[above] {\scriptsize $C$};
\fill[blue!80!black] (4.3,3.2) circle (0.07) node[above] {\scriptsize $Y$};
\fill[blue!80!black] (4.9,3.2) circle (0.07) node[above] {\scriptsize $D$};
\end{tikzpicture}
\end{center}

Indique qué afirmaciones son verdaderas:
\begin{enumerate}[label=\Roman*., leftmargin=*, itemsep=4pt, topsep=6pt]
\item En $X$ la muestra se encuentra como líquido.
\item La temperatura de ebullición es $400^\circ\text{C}$.
\item En $Y$ existe un equilibrio líquido-vapor.
\end{enumerate}
\end{minipage}

\vspace{0.25cm}
\begin{tabular}{p{2.9cm} p{2.9cm}}
A) Solo I & D) I y III \\
B) Solo II & E) II y III \\
C) Solo III & \\
\end{tabular}

\vspace{0.45cm}

\begin{center}
\textbf{\large MATEMÁTICA}
\end{center}

\vspace{0.25cm}

\noindent\begin{minipage}{\linewidth}
\textbf{13.} Se tienen 3 tipos de frutas A, B y C, cuyos precios por kilo son $4k$, $2k$ y $k$ respectivamente. Se nos pide preparar una ensalada de frutas con una receta que establece las siguientes proporciones:
$$\frac{2}{3}\text{ kg de A,}\qquad \frac{1}{4}\text{ kg de B,}\qquad \frac{1}{3}\text{ kg de C.}$$
Determine el precio medio, por kilo, de la ensalada.
\end{minipage}

\vspace{0.25cm}
\begin{tabular}{p{2.9cm} p{2.9cm}}
A) $\dfrac{8}{5}k$ & D) $\dfrac{14}{5}k$ \\[6pt]
B) $\dfrac{13}{4}k$ & E) $\dfrac{7}{4}k$ \\[6pt]
C) $\dfrac{7}{3}k$ & \\
\end{tabular}

\vspace{0.45cm}

\noindent\begin{minipage}{\linewidth}
\textbf{14.} Dado los pesos de 10 niños en kilogramos:
$42\text{ kg}$, $38\text{ kg}$, $46\text{ kg}$, $40\text{ kg}$, $43\text{ kg}$, $48\text{ kg}$, $45\text{ kg}$, $43\text{ kg}$, $41\text{ kg}$ y $49\text{ kg}$.

Se tiene las siguientes proposiciones:
\begin{enumerate}[label=\Roman*., leftmargin=*, itemsep=4pt, topsep=6pt]
\item La moda de la distribución es $43\text{ kg}$.
\item El promedio es menor que $43\text{ kg}$.
\item La mediana coincide con la moda.
\end{enumerate}
Indicar las proposiciones verdaderas:
\end{minipage}

\vspace{0.25cm}
\begin{tabular}{p{2.9cm} p{2.9cm}}
A) Solo I & D) Solo II y III \\
B) Solo I y II & E) I, II y III \\
C) Solo I y III & \\
\end{tabular}

\vspace{0.45cm}

\noindent\begin{minipage}{\linewidth}
\textbf{15.} Se debe colocar en una fila 10 banderas de las cuales 6 son blancas y 4 son rojas. Calcular la probabilidad de que las banderas de los extremos resulten de color diferentes y la secuencia de los colores sean diferentes.
\end{minipage}

\vspace{0.25cm}
\begin{tabular}{p{2.9cm} p{2.9cm}}
A) $0,4\overline{1}$ & D) $0,6$ \\
B) $0,5$ & E) $0,6\overline{5}$ \\
C) $0,5\overline{3}$ & \\
\end{tabular}

\vspace{0.45cm}

\noindent\begin{minipage}{\linewidth}
\textbf{16.} Dada la siguiente expresión:
$$E = 123_{(4)} + 123_{(5)} + 123_{(6)} + 123_{(7)}$$
Expresar ``$E$'' en base $8$, luego determine el valor de la suma de los dígitos de dicha representación.
\end{minipage}

\vspace{0.25cm}
\begin{tabular}{p{2.9cm} p{2.9cm}}
A) $13$ & D) $16$ \\
B) $14$ & E) $17$ \\
C) $15$ & \\
\end{tabular}

\vspace{0.45cm}

\end{document}
