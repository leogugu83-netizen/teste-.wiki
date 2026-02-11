<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Catheter Occupation Calculator</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        input { margin: 5px 0; }
    </style>
</head>
<body>
    <h1>Catheter Occupation Calculator</h1>
    <label for="french">French Size (Fr):</label>
    <input type="number" id="french" min="1" placeholder="Enter French size"><br>

    <button onclick="calculate()">Calculate</button>

    <h2>Results:</h2>
    <div id="results">
        <p id="cm"></p>
        <p id="occupationPercentage"></p>
        <p id="areas"></p>
    </div>

    <script>
        function calculate() {
            const french = document.getElementById('french').value;
            const cm = (french / 3).toFixed(2);
            const area = Math.PI * Math.pow(cm / 2, 2);
            const occupationPercentage = (area / (Math.PI * Math.pow(1, 2)) * 100).toFixed(2); // Assuming a reference diameter of 1cm

            document.getElementById('cm').innerText = `Converted to cm: ${cm} cm`;
            document.getElementById('occupationPercentage').innerText = `Occupation Percentage: ${occupationPercentage}%`;
            document.getElementById('areas').innerText = `Area: ${area.toFixed(2)} cm²`;
        }
    </script>
</body>
</html>