# sleep-calculator-site
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sleep Calculator by Muhammad Bilal</title>
<link rel="stylesheet" href="styles.css">
<meta name="description" content="Muhammad Bilal Sleep Calculator – بہتر نیند کیلکولیٹر">
<meta name="keywords" content="Sleep Calculator, نیند کیلکولیٹر, Muhammad Bilal, Sleep Tips">
<link rel="icon" href="assets/favicon.ico" type="image/x-icon">
</head>
<body>
<h1>Sleep Calculator</h1>
<label>Enter your wake-up time:</label>
<input type="time" id="wake-time">
<button onclick="calculateSleep()">Calculate Best Sleep Time</button>
<p id="result"></p>
<script src="calculator.js"></script>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>About Sleep Calculator</title>
<link rel="stylesheet" href="styles.css">
<link rel="icon" href="assets/favicon.ico" type="image/x-icon">
</head>
<body>
<h1>About Sleep Calculator</h1>
<p>This tool helps you plan healthy sleep cycles. Developed by Muhammad Bilal.</p>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sleep Tips</title>
<link rel="stylesheet" href="styles.css">
<link rel="icon" href="assets/favicon.ico" type="image/x-icon">
</head>
<body>
<h1>Sleep Tips</h1>
<ul>
<li>Go to bed at a consistent time</li>
<li>Keep your room dark and quiet</li>
<li>Avoid screens 1 hour before bed</li>
<li>Relax before sleeping</li>
</ul>
</body>
</html>body { font-family: Arial, sans-serif; margin: 20px; background: #f0f8ff; }
h1 { color: #003366; }
label { display: block; margin: 10px 0 5px; }
input, button { padding: 10px; margin-top: 10px; }
button { cursor: pointer; background: #003366; color: white; border: none; border-radius: 5px; }
#result { margin-top: 15px; font-weight: bold; }function calculateSleep() {
    let wakeTime = document.getElementById('wake-time').value;
    if(!wakeTime) { alert('Please enter your wake-up time'); return; }
    let [h, m] = wakeTime.split(':').map(Number);
    let result = [];
    for(let i=6; i<=9; i++){
        let sleepHour = (h - i + 24) % 24;
        result.push(sleepHour.toString().padStart(2,'0') + ':' + m.toString().padStart(2,'0'));
    }
    document.getElementById('result').innerText = 'Best times to sleep: ' + result.join(', ');
}AAABAAEAEBAAAAEAIABoBAAAFgAAACgAAAAQAAAAIAAAAAEAGAAAAAAAAAMAAAAAAAAAAAAA
AAAAAAAAAAAAAAD///8A////AP///wD///8A////AP///wD///8A////AP///wD///8A////AP
///wD///8A////AP///wD///8A////AP///wD///8A////AP///wD///8A////AP///wD///8A
////AP///wD///8A////AP///wD///8AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAbase64 -d favicon.ico.base64 > favicon.ico
