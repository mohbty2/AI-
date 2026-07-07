**Task 2:**

## 1\. Accessing the Platform

1. Go to the website of gemini  
2. Click Sign Up or Log In in the top-right corner.  
3. Authenticate quickly using your Google, Apple, or email account.

## 2\. Setting Up the Workspace

1. Locate and select the Generative Fill or Inpainting tool from the main menu.  
2. Click Upload and select your primary background image

## 3\. Adding the Subject

1. Add a image of what youd like added.  
2. Click generate  
3. Browse the generated options. Choose the option where the lighting direction matches the rest of the herd and the shadows blend naturally into the grass.  
4. Click Apply or Save to lock in the change.  
5. Save the picture

**Task 3:**

### Edges

`HALO → ZEPHY`

`HALO → TARO`

`ZEPHY → ROGUE`

`ZEPHY → OPAL` (weight 2\)

`TARO ↔ MAVEN`

`TARO ↔ OPAL`

`ROGUE ↔ PRISM`

`OPAL → LUMA`

`MAVEN → LUMA` (weight 2\)

`MAVEN → JETTA`

`PRISM → HERA`

`LUMA ↔ HERA`

`JETTA → HERA` (weight 2\)

`LUMA ↔ JETTA`

`PRISM ↔ LUMA`

Start node: `HALO`  
 Goal node: `HERA`

**Task 4:**

\<\!doctype html\>  
\<html\>  
\<head\>  
  \<meta charset='utf-8'\>  
  \<title\>GPA Calculator\</title\>  
  \<style\>  
    :root {  
      \--blue: \#2f6fed;  
      \--blue-dark: \#2456bd;  
      \--ink: \#1c2430;  
      \--muted: \#5b6472;  
      \--border: \#e3e7ee;  
      \--bg: \#eef2f7;  
    }

    \* {  
      box-sizing: border-box;  
    }

    body {  
      font-family: 'Segoe UI', Arial, sans-serif;  
      background: var(--bg);  
      margin: 0;  
      color: var(--ink);  
    }

    .card {  
      max-width: 1000px;  
      margin: 36px auto;  
      background: \#fff;  
      padding: 32px 36px;  
      border-radius: 14px;  
      box-shadow: 0 4px 20px rgba(20, 30, 60, .08);  
      border: 1px solid var(--border);  
    }

    h1 {  
      margin: 0 0 4px 0;  
      font-size: 24px;  
      font-weight: 700;  
      display: flex;  
      align-items: center;  
      gap: 10px;  
      line-height: 1.3;  
    }

    p {  
      color: var(--muted);  
      line-height: 1.5;  
    }

    table {  
      width: 100%;  
      border-collapse: collapse;  
      margin-top: 18px;  
      font-size: 14px;  
    }

    th, td {  
      border: 1px solid var(--border);  
      padding: 10px 12px;  
      text-align: left;  
    }

    th {  
      background: var(--blue);  
      color: \#fff;  
      font-weight: 600;  
      position: sticky;  
      top: 0;  
    }

    tbody tr:nth-child(even) {  
      background: \#f7f9fc;  
    }

    tbody tr:hover {  
      background: \#eaf1ff;  
    }

    button {  
      padding: 11px 18px;  
      margin: 16px 8px 4px 0;  
      border: none;  
      border-radius: 8px;  
      background: var(--blue);  
      color: \#fff;  
      cursor: pointer;  
      font-size: 14px;  
      font-weight: 600;  
      transition: background .15s ease, transform .1s ease;  
    }

    button:hover {  
      background: var(--blue-dark);  
    }

    button:active {  
      transform: scale(0.98);  
    }

    \#out {  
      margin-top: 14px;  
      font-size: 20px;  
      color: var(--ink);  
    }

    /\* tooltip / info icon \*/  
    .tip {  
      position: relative;  
      display: inline-flex;  
      align-items: center;  
      justify-content: center;  
      width: 26px;  
      height: 26px;  
      font-size: 15px;  
      font-weight: 700;  
      color: \#fff;  
      background: var(--blue);  
      border-radius: 50%;  
      cursor: pointer;  
      flex-shrink: 0;  
    }

    .tt {  
      display: none;  
      position: absolute;  
      left: 34px;  
      top: \-10px;  
      width: 560px;  
      max-height: 480px;  
      overflow-y: auto;  
      background: \#fff;  
      border: 1px solid var(--border);  
      padding: 20px 22px;  
      border-radius: 10px;  
      box-shadow: 0 8px 28px rgba(20, 30, 60, .18);  
      font-size: 13.5px;  
      line-height: 1.55;  
      color: var(--ink);  
      z-index: 10;  
    }

    .tip.open .tt {  
      display: block;  
    }

    .tt-close {  
      position: sticky;  
      top: 0;  
      float: right;  
      margin: \-6px \-8px 6px 6px;  
      width: 26px;  
      height: 26px;  
      border: none;  
      border-radius: 6px;  
      background: \#f1f4f9;  
      color: var(--muted);  
      font-size: 16px;  
      cursor: pointer;  
      line-height: 1;  
    }

    .tt-close:hover {  
      background: \#e3e7ee;  
      color: var(--ink);  
    }

    .tt h3 {  
      margin: 0 0 10px 0;  
      font-size: 15px;  
      color: var(--blue-dark);  
    }

    .tt h4 {  
      margin: 16px 0 6px 0;  
      font-size: 13.5px;  
      color: var(--blue-dark);  
    }

    .tt p {  
      color: var(--ink);  
      margin: 8px 0;  
    }

    .tt ol {  
      margin: 8px 0;  
      padding-left: 20px;  
    }

    .tt li {  
      margin: 6px 0;  
    }

    .tt table {  
      margin-top: 8px;  
      font-size: 12.5px;  
    }

    .tt th {  
      background: \#eaf1ff;  
      color: var(--ink);  
      position: static;  
    }

    .tt td {  
      padding: 6px 8px;  
    }

    .tt .note {  
      font-size: 12px;  
      color: var(--muted);  
      border-top: 1px dashed var(--border);  
      margin-top: 12px;  
      padding-top: 10px;  
    }

    .tt::-webkit-scrollbar {  
      width: 8px;  
    }

    .tt::-webkit-scrollbar-thumb {  
      background: \#c7d2e3;  
      border-radius: 4px;  
    }  
  \</style\>  
\</head\>  
\<body\>  
  \<div class='card'\>  
    \<h1\>  
      Computer Engineering (International) (ENG)  
      \<span class='tip' id='tipIcon' onclick='toggleTip(event)'\>  
        ❗  
        \<div class='tt' id='tipBox'\>  
          \<button class='tt-close' onclick='closeTip(event)'\>\&times;\</button\>  
          \<h3\>LEPL Ilia State University — GPA Calculation Rules (translated)\</h3\>  
          \<ol\>  
            \<li\>GPA (Grade Point Average) is the sum, across all completed courses, of each course's GP (Grade Point) multiplied by its credits, divided by the total number of credits:\<br\>\<b\>GPA \= Σ(GP × Credits) / ΣCredits\</b\>\</li\>  
            \<li\>GP (Grade Point) is the grade earned in a course, converted to a 4.00-point scale.\</li\>  
            \<li\>Under the GP system, grades fall into these categories:  
              \<table\>  
                \<tr\>\<th\>Grade\</th\>\<th\>Score\</th\>\</tr\>  
                \<tr\>\<td\>A+\</td\>\<td\>96–100\</td\>\</tr\>  
                \<tr\>\<td\>A\</td\>\<td\>91–95\</td\>\</tr\>  
                \<tr\>\<td\>B\</td\>\<td\>81–90\</td\>\</tr\>  
                \<tr\>\<td\>C\</td\>\<td\>71–80\</td\>\</tr\>  
                \<tr\>\<td\>D\</td\>\<td\>61–70\</td\>\</tr\>  
                \<tr\>\<td\>E\</td\>\<td\>51–60\</td\>\</tr\>  
                \<tr\>\<td\>F\</td\>\<td\>0–50\</td\>\</tr\>  
              \</table\>  
            \</li\>  
            \<li\>An E grade (51–60) is fixed at 1.00 GP. Grades D, C, B, and A (61–95 points) rise evenly, in steps of about 1/12 (≈0.08) per point. An A+ grade (96–100) is fixed at 4.00 GP.\</li\>  
            \<li\>GPA is awarded for every academic program at the university except doctoral studies, and is not awarded for certificate programs.\</li\>  
            \<li\>Only the final GPA is issued, and it appears on the Diploma Supplement. This does not apply to the single-cycle Diploma Physician program.\</li\>  
            \<li\>The final GPA is rounded to one decimal place.\</li\>  
          \</ol\>  
          \<h4\>Table 1 — Cumulative GP by grade category\</h4\>  
          \<table\>  
            \<tr\>\<th\>Grade\</th\>\<th\>Score range\</th\>\<th\>Cumulative GP\</th\>\</tr\>  
            \<tr\>\<td\>A+\</td\>\<td\>96–100\</td\>\<td\>4.00\</td\>\</tr\>  
            \<tr\>\<td\>A\</td\>\<td\>91–95\</td\>\<td\>3.92\</td\>\</tr\>  
            \<tr\>\<td\>B\</td\>\<td\>81–90\</td\>\<td\>3.50\</td\>\</tr\>  
            \<tr\>\<td\>C\</td\>\<td\>71–80\</td\>\<td\>2.67\</td\>\</tr\>  
            \<tr\>\<td\>D\</td\>\<td\>61–70\</td\>\<td\>1.83\</td\>\</tr\>  
            \<tr\>\<td\>E\</td\>\<td\>51–60\</td\>\<td\>1.00\</td\>\</tr\>  
            \<tr\>\<td\>F\</td\>\<td\>0–50\</td\>\<td\>0.00\</td\>\</tr\>  
          \</table\>  
          \<p class='note'\>Note: GP is "frozen" within the E and A+ ranges because differences within those ranges aren't considered meaningful — any score from 51–60 counts as equally low, and any score from 96–100 counts as equally excellent. GPA is rounded to one decimal place for the Diploma Supplement.\</p\>  
        \</div\>  
      \</span\>  
    \</h1\>

    \<p\>Use the second button to calculate GPA assuming \<b\>Introduction to Artificial Intelligence\</b\> receives \<b\>current score \+ 30 exam points\</b\>.\</p\>

    \<table id='t'\>  
      \<tr\>\<th\>Course\</th\>\<th\>Credit\</th\>\<th\>Grade\</th\>\<th\>Passed\</th\>\</tr\>  
      \<tr\>\<td\>Academic Techniques (ENG)\</td\>\<td\>6\</td\>\<td\>71\</td\>\<td\>Yes\</td\>\</tr\>  
      \<tr\>\<td\>Basics of Physics I (including Lab) (ENG)\</td\>\<td\>8\</td\>\<td\>63\</td\>\<td\>Yes\</td\>\</tr\>  
      \<tr\>\<td\>Basics of Physics II (ENG)\</td\>\<td\>6\</td\>\<td\>62\</td\>\<td\>Yes\</td\>\</tr\>  
      \<tr\>\<td\>Calculus I (ENG)\</td\>\<td\>6\</td\>\<td\>0\</td\>\<td\>No\</td\>\</tr\>  
      \<tr\>\<td\>Practical Course of Georgian for Foreigners (A1.1a)\</td\>\<td\>6\</td\>\<td\>83\</td\>\<td\>Yes\</td\>\</tr\>  
      \<tr\>\<td\>Practical Course of Georgian for Foreigners (A1.1b)\</td\>\<td\>6\</td\>\<td\>62\</td\>\<td\>Yes\</td\>\</tr\>  
      \<tr\>\<td\>Algorithms and Data Structures (ENG)\</td\>\<td\>6\</td\>\<td\>53\</td\>\<td\>Yes\</td\>\</tr\>  
      \<tr\>\<td\>Computer Organization (ENG)\</td\>\<td\>6\</td\>\<td\>74\</td\>\<td\>Yes\</td\>\</tr\>  
      \<tr\>\<td\>Introduction to Artificial Intelligence (ENG)\</td\>\<td\>6\</td\>\<td\>41\</td\>\<td\>No\</td\>\</tr\>  
      \<tr\>\<td\>Introduction to Programming (ENG)\</td\>\<td\>6\</td\>\<td\>93\</td\>\<td\>Yes\</td\>\</tr\>  
      \<tr\>\<td\>Operating Systems (ENG)\</td\>\<td\>6\</td\>\<td\>100\</td\>\<td\>Yes\</td\>\</tr\>  
      \<tr\>\<td\>Database Systems (ENG)\</td\>\<td\>6\</td\>\<td\>100\</td\>\<td\>Yes\</td\>\</tr\>  
      \<tr\>\<td\>Computer Networks (ENG)\</td\>\<td\>6\</td\>\<td\>100\</td\>\<td\>Yes\</td\>\</tr\>  
      \<tr\>\<td\>Digital Logic Design (ENG)\</td\>\<td\>6\</td\>\<td\>100\</td\>\<td\>Yes\</td\>\</tr\>  
      \<tr\>\<td\>Software Engineering (ENG)\</td\>\<td\>6\</td\>\<td\>100\</td\>\<td\>Yes\</td\>\</tr\>  
    \</table\>

    \<button onclick='calc(false)'\>Calculate\</button\>  
    \<button onclick='calc(true)'\>Calculate with Introduction to AI\</button\>  
    \<h2 id='out'\>\</h2\>  
  \</div\>

  \<script\>  
    var tipTimer \= null;

    function toggleTip(e) {  
      e.stopPropagation();  
      document.getElementById('tipIcon').classList.toggle('open');  
    }

    function closeTip(e) {  
      e.stopPropagation();  
      document.getElementById('tipIcon').classList.remove('open');  
    }

    document.addEventListener('click', function (e) {  
      var tip \= document.getElementById('tipIcon');  
      if (tip.classList.contains('open') && \!tip.contains(e.target)) {  
        tip.classList.remove('open');  
      }  
    });

    (function () {  
      var tip \= document.getElementById('tipIcon');  
      tip.addEventListener('mouseenter', function () {  
        clearTimeout(tipTimer);  
        tip.classList.add('open');  
      });  
      tip.addEventListener('mouseleave', function () {  
        tipTimer \= setTimeout(function () {  
          tip.classList.remove('open');  
        }, 500);  
      });  
    })();

    function gp(s) {  
      if (s \<= 50\) return 0;  
      if (s \<= 60\) return 1;  
      if (s \>= 96\) return 4;  
      return 1 \+ ((s \- 60\) / 12);  
    }

    function calc(ai) {  
      let sum \= 0, csum \= 0, r \= document.getElementById('t').rows;  
      for (let i \= 1; i \< r.length; i++) {  
        let c \= \+r\[i\].cells\[1\].innerText;  
        let g \= \+r\[i\].cells\[2\].innerText;  
        if (ai && r\[i\].cells\[0\].innerText.includes('Artificial Intelligence')) g \= Math.min(100, g \+ 30);  
        sum \+= gp(g) \* c;  
        csum \+= c;  
      }  
      document.getElementById('out').innerText \= 'Calculated GPA: ' \+ (sum / csum).toFixed(2);  
    }  
  \</script\>  
\</body\>  
\</html\>  
