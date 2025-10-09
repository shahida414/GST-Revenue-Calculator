# GST-Revenue-Calculator
my resume a web
Index.Html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GST Revenue Calculator</title>
    <style>
        /* CSS Styling */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #333;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            background-color: #ffffff;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            padding: 40px;
            max-width: 500px;
            width: 100%;
        }

        h1 {
            color: #4a4a4a;
            text-align: center;
            margin-bottom: 30px;
            font-size: 2rem;
        }

        .input-group {
            margin-bottom: 25px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #555;
        }

        input {
            width: 100%;
            padding: 15px;
            border: 2px solid #e1e1e1;
            border-radius: 8px;
            font-size: 16px;
            transition: border-color 0.3s;
        }

        input:focus {
            outline: none;
            border-color: #764ba2;
        }

        .button-group {
            display: flex;
            gap: 15px;
            margin-bottom: 25px;
        }

        button {
            flex: 1;
            padding: 15px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        #calculateBtn {
            background-color: #667eea;
            color: white;
        }

        #calculateBtn:hover {
            background-color: #5a6fd8;
            transform: translateY(-2px);
        }

        #clearBtn {
            background-color: #f0f0f0;
            color: #333;
        }

        #clearBtn:hover {
            background-color: #e0e0e0;
        }

        .results {
            margin-top: 25px;
            padding: 25px;
            background-color: #f8f9fa;
            border-radius: 8px;
            border-left: 5px solid #667eea;
            display: none;
        }

        .results h3 {
            color: #4a4a4a;
            margin-bottom: 15px;
        }

        .result-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            padding-bottom: 10px;
            border-bottom: 1px solid #e9ecef;
        }

        .result-item:last-child {
            border-bottom: none;
            font-weight: bold;
            font-size: 1.1em;
            color: #2c3e50;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>GST Revenue Calculator</h1>
        <form id="gstForm">
            <div class="input-group">
                <label for="revenue">Enter Gross Revenue (Pre-GST):</label>
                <input type="number" id="revenue" placeholder="e.g., 10000" required>
            </div>
            <div class="input-group">
                <label for="gstRate">GST Rate (%):</label>
                <input type="number" id="gstRate" placeholder="e.g., 18" value="18" required>
            </div>
            <div class="button-group">
                <button type="button" id="calculateBtn">Calculate</button>
                <button type="reset" id="clearBtn">Clear</button>
            </div>
        </form>
        <div id="results" class="results">
            <!-- Results will be displayed here by JavaScript -->
        </div>
    </div>

    <script>
        // JavaScript Logic
        document.getElementById('calculateBtn').addEventListener('click', function() {
            // Get input values
            const revenue = parseFloat(document.getElementById('revenue').value);
            const gstRate = parseFloat(document.getElementById('gstRate').value);

            // Basic validation
            if (isNaN(revenue) || isNaN(gstRate) || revenue < 0 || gstRate < 0) {
                alert("Please enter valid, non-negative numbers in both fields.");
                return;
            }

            // Perform calculations
            const gstAmount = (revenue * gstRate) / 100;
            const totalRevenue = revenue + gstAmount;

            // Get the results div
            const resultsDiv = document.getElementById('results');

            // Create the results HTML
            resultsDiv.innerHTML = `
                <h3>Calculation Results:</h3>
                <div class="result-item">
                    <span>Original Revenue:</span>
                    <span>₹${revenue.toLocaleString('en-IN', { maximumFractionDigits: 2 })}</span>
                </div>
                <div class="result-item">
                    <span>GST (${gstRate}%):</span>
                    <span>₹${gstAmount.toLocaleString('en-IN', { maximumFractionDigits: 2 })}</span>
                </div>
                <div class="result-item">
                    <span>Total Revenue (Incl. GST):</span>
                    <span>₹${totalRevenue.toLocaleString('en-IN', { maximumFractionDigits: 2 })}</span>
                </div>
            `;
            
            // Show the results
            resultsDiv.style.display = 'block';
        });

        // Clear results when the form is reset
        document.getElementById('gstForm').addEventListener('reset', function() {
            document.getElementById('results').style.display = 'none';
        });
    </script>
</body>
</html>
