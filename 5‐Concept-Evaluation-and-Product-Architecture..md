<!DOCTYPE html>
<html>
<head>
<title>Concept Evaluation</title>

<style>
body {
    font-family: Arial;
    background: #0f172a;
    color: #e2e8f0;
    padding: 20px;
}

h1, h2 {
    color: #38bdf8;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin: 20px 0;
}

th, td {
    border: 1px solid #94a3b8;
    padding: 10px;
    text-align: center;
}

th {
    background: #1e293b;
}

.section {
    background: #1e293b;
    padding: 20px;
    margin: 20px 0;
    border-radius: 10px;
}

img {
    width: 250px;
    margin: 10px;
    border-radius: 10px;
}
</style>

</head>

<body>

<h1>5. Concept Evaluation and Product Architecture</h1>

<div class="section">
<h2>Task 1: Assign Weights</h2>
<table>
<tr><th>Objective</th><th>Weight</th></tr>
<tr><td>Safety</td><td>9</td></tr>
<tr><td>Ease of Use</td><td>7</td></tr>
<tr><td>Portability</td><td>5</td></tr>
<tr><td>Use of Standard</td><td>6</td></tr>
<tr><td>Cost</td><td>8</td></tr>
</table>
</div>

<div class="section">
<h2>Task 2: Pugh Chart</h2>
<table>
<tr>
<th>Criteria</th><th>Weight</th>
<th>D1</th><th>D2</th><th>D3</th><th>D4</th><th>D5</th>
</tr>

<tr><td>Safety</td><td>9</td><td>0</td><td>-</td><td>+</td><td>+</td><td>-</td></tr>
<tr><td>Ease of use</td><td>7</td><td>0</td><td>-</td><td>+</td><td>-</td><td>-</td></tr>
<tr><td>Portability</td><td>5</td><td>0</td><td>+</td><td>+</td><td>-</td><td>-</td></tr>
<tr><td>Use of standard</td><td>6</td><td>0</td><td>+</td><td>+</td><td>+</td><td>-</td></tr>
<tr><td>Cost</td><td>8</td><td>0</td><td>+</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>Score (+)</td><td></td><td>0</td><td>13</td><td>27</td><td>15</td><td>0</td></tr>
<tr><td>Score (-)</td><td></td><td>0</td><td>22</td><td>8</td><td>20</td><td>52</td></tr>
<tr><td><b>Total</b></td><td></td><td>0</td><td>-9</td><td>19</td><td>-5</td><td>-52</td></tr>
</table>
</div>

<div class="section">
<h2>5.1 Justification</h2>
<table>
<tr>
<th>Design</th><th>Objective</th><th>Score</th><th>Justification</th>
</tr>

<tr><td>1</td><td>All</td><td>Datum</td><td>Used as reference design</td></tr>

<tr><td>2</td><td>Safety</td><td>9</td><td>Better stability</td></tr>
<tr><td>2</td><td>Ease</td><td>7</td><td>Improved mechanism</td></tr>

<tr><td>3</td><td>Safety</td><td>9</td><td>More enclosed area</td></tr>

<tr><td>4</td><td>Ease</td><td>7</td><td>Lever makes operation easier</td></tr>

<tr><td>5</td><td>Safety</td><td>9</td><td>Complex mechanism reduces safety</td></tr>

</table>
</div>

<div class="section">
<h2>5.2 Concept Generation</h2>

<h3>Concept 1</h3>
<img src="img1.jpg">

<h3>Concept 2</h3>
<img src="img2.jpg">

<h3>Concept 3</h3>
<img src="img3.jpg">

<h3>Concept 4</h3>
<img src="img4.jpg">

<h3>Concept 5</h3>
<img src="img5.jpg">

</div>

<div class="section">
<h2>5.3 Product Architecture</h2>

<ul>
<li><b>Safety:</b> Chain guard, Emergency stop, Overload protection</li>
<li><b>Control System:</b> PLC, Sensors, Start/Stop</li>
<li><b>Movement:</b> Motor, Chain drive, Sprockets</li>
<li><b>Stacking:</b> Tray, Star wheel, Guides</li>
</ul>

</div>

<div class="section">
<h2>5.4 Functional Clustering</h2>

<table>
<tr>
<th>Safety</th>
<th>Control</th>
<th>Stacking</th>
<th>Movement</th>
</tr>

<tr>
<td>Chain guard</td>
<td>PLC</td>
<td>Tray platform</td>
<td>DC Motor</td>
</tr>

<tr>
<td>Emergency stop</td>
<td>Sensors</td>
<td>Star wheel</td>
<td>Chain drive</td>
</tr>

<tr>
<td>Overload protection</td>
<td>Buttons</td>
<td>Alignment</td>
<td>Sprockets</td>
</tr>

<tr>
<td>Anti-slip</td>
<td>Controller</td>
<td>Stopper</td>
<td>Conveyor</td>
</tr>

</table>

</div>

</body>
</html>