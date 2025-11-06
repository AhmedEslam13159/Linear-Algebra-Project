<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RREF Solver - Gaussian Elimination</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .header {
            text-align: center;
            color: white;
            margin-bottom: 30px;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .header p {
            font-size: 1.1em;
            opacity: 0.9;
        }

        .card {
            background: white;
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            margin-bottom: 20px;
        }

        .input-section {
            margin-bottom: 25px;
        }

        .input-group {
            display: flex;
            gap: 15px;
            align-items: center;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .input-group label {
            font-weight: 600;
            color: #333;
            font-size: 1.1em;
        }

        .input-group input[type="number"] {
            padding: 12px 20px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 1em;
            width: 100px;
            transition: border-color 0.3s;
        }

        .input-group input[type="number"]:focus {
            outline: none;
            border-color: #667eea;
        }

        .btn {
            padding: 12px 30px;
            border: none;
            border-radius: 8px;
            font-size: 1em;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        .btn-primary {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 12px rgba(0,0,0,0.2);
        }

        .btn-success {
            background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
            color: white;
        }

        .btn-success:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 12px rgba(0,0,0,0.2);
        }

        .btn-secondary {
            background: #f0f0f0;
            color: #333;
        }

        .btn-secondary:hover {
            background: #e0e0e0;
        }

        .matrix-input-area {
            margin-top: 20px;
        }

        .matrix-row {
            display: flex;
            gap: 10px;
            margin-bottom: 12px;
            align-items: center;
        }

        .matrix-row label {
            font-weight: 600;
            color: #667eea;
            min-width: 70px;
        }

        .matrix-row input {
            flex: 1;
            padding: 10px 15px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 1em;
            transition: border-color 0.3s;
        }

        .matrix-row input:focus {
            outline: none;
            border-color: #667eea;
        }

        .example-text {
            color: #666;
            font-size: 0.9em;
            font-style: italic;
            margin-top: 5px;
        }

        .output-section {
            margin-top: 30px;
        }

        .tabs {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            border-bottom: 2px solid #eee;
        }

        .tab {
            padding: 12px 25px;
            background: none;
            border: none;
            border-bottom: 3px solid transparent;
            cursor: pointer;
            font-size: 1em;
            font-weight: 600;
            color: #666;
            transition: all 0.3s;
        }

        .tab.active {
            color: #667eea;
            border-bottom-color: #667eea;
        }

        .tab:hover {
            color: #667eea;
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
        }

        .result-box {
            background: #f8f9fa;
            border: 2px solid #e9ecef;
            border-radius: 10px;
            padding: 20px;
            font-family: 'Courier New', monospace;
            white-space: pre-wrap;
            max-height: 500px;
            overflow-y: auto;
            font-size: 0.95em;
            line-height: 1.6;
        }

        .solution-highlight {
            background: #e7f3ff;
            border-left: 4px solid #2196F3;
            padding: 15px;
            margin: 10px 0;
            border-radius: 5px;
        }

        .solution-highlight.success {
            background: #e8f5e9;
            border-left-color: #4CAF50;
        }

        .solution-highlight.warning {
            background: #fff3e0;
            border-left-color: #ff9800;
        }

        .solution-highlight.error {
            background: #ffebee;
            border-left-color: #f44336;
        }

        .hidden {
            display: none;
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 1.8em;
            }

            .card {
                padding: 20px;
            }

            .input-group {
                flex-direction: column;
                align-items: stretch;
            }

            .input-group input[type="number"] {
                width: 100%;
            }
        }

        .step-item {
            margin-bottom: 20px;
            padding: 15px;
            background: white;
            border-radius: 8px;
            border-left: 4px solid #667eea;
        }

        .step-title {
            font-weight: 600;
            color: #667eea;
            margin-bottom: 10px;
        }

        .matrix-display {
            background: #f8f9fa;
            padding: 10px;
            border-radius: 5px;
            margin-top: 10px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🧮 RREF Solver</h1>
            <p>Gaussian Elimination - Reduced Row Echelon Form Calculator</p>
        </div>

        <div class="card">
            <div class="input-section">
                <h2 style="margin-bottom: 20px; color: #333;">📝 Input Matrix</h2>
                
                <div class="input-group">
                    <label for="rowCount">Number of equations:</label>
                    <input type="number" id="rowCount" min="1" max="10" value="3">
                    <button class="btn btn-primary" onclick="createMatrixInputs()">Create Matrix</button>
                </div>

                <div id="matrixInputArea" class="matrix-input-area hidden">
                    <p class="example-text">💡 Enter each row as space-separated numbers (e.g., "2 1 -1 8")</p>
                    <div id="matrixRows"></div>
                    <div style="margin-top: 20px; display: flex; gap: 10px;">
                        <button class="btn btn-success" onclick="solveMatrix()">🚀 Solve System</button>
                        <button class="btn btn-secondary" onclick="clearAll()">🔄 Clear All</button>
                    </div>
                </div>
            </div>
        </div>

        <div id="outputCard" class="card hidden">
            <div class="output-section">
                <h2 style="margin-bottom: 20px; color: #333;">📊 Results</h2>
                
                <div class="tabs">
                    <button class="tab active" onclick="switchTab('solution')">✅ Solution</button>
                    <button class="tab" onclick="switchTab('steps')">📝 Steps</button>
                    <button class="tab" onclick="switchTab('matrix')">📋 RREF Matrix</button>
                </div>

                <div id="solutionTab" class="tab-content active">
                    <div id="solutionOutput"></div>
                </div>

                <div id="stepsTab" class="tab-content">
                    <div id="stepsOutput" class="result-box"></div>
                </div>

                <div id="matrixTab" class="tab-content">
                    <div id="matrixOutput" class="result-box"></div>
                </div>
            </div>
        </div>
    </div>

    <script>
        let currentMatrix = [];

        function createMatrixInputs() {
            const rowCount = parseInt(document.getElementById('rowCount').value);
            
            if (rowCount < 1 || rowCount > 10) {
                alert('Please enter a number between 1 and 10');
                return;
            }

            const matrixRows = document.getElementById('matrixRows');
            matrixRows.innerHTML = '';
            
            for (let i = 0; i < rowCount; i++) {
                const rowDiv = document.createElement('div');
                rowDiv.className = 'matrix-row';
                rowDiv.innerHTML = `
                    <label>Row ${i+1}:</label>
                    <input type="text" id="row${i}" placeholder="Enter numbers separated by spaces">
                `;
                matrixRows.appendChild(rowDiv);
            }

            document.getElementById('matrixInputArea').classList.remove('hidden');
        }

        function formatNumber(num) {
            if (Math.abs(num - Math.round(num)) < 1e-10) {
                return Math.round(num).toString();
            }
            return num.toFixed(4);
        }

        function matrixToString(matrix) {
            let result = '[\n';
            for (let row of matrix) {
                result += '  [' + row.map(x => formatNumber(x)).join(', ') + ']\n';
            }
            result += ']';
            return result;
        }

        function rrefWithSteps(A) {
            A = A.map(row => [...row]);
            const steps = [];
            const rows = A.length;
            const cols = A[0].length;
            let lead = 0;
            let stepNumber = 1;

            steps.push({
                type: 'initial',
                description: 'Initial Matrix',
                matrix: A.map(row => [...row])
            });

            for (let r = 0; r < rows; r++) {
                if (lead >= cols) break;

                let i = r;
                while (i < rows && Math.abs(A[i][lead]) < 1e-10) {
                    i++;
                }

                if (i === rows) {
                    lead++;
                    continue;
                }

                if (i !== r) {
                    [A[i], A[r]] = [A[r], A[i]];
                    steps.push({
                        type: 'swap',
                        number: stepNumber++,
                        description: `Swap R${i+1} ↔ R${r+1}`,
                        matrix: A.map(row => [...row])
                    });
                }

                if (Math.abs(A[r][lead] - 1) > 1e-10) {
                    const divisor = A[r][lead];
                    for (let j = 0; j < cols; j++) {
                        A[r][j] /= divisor;
                    }
                    steps.push({
                        type: 'scale',
                        number: stepNumber++,
                        description: `R${r+1} ÷ ${formatNumber(divisor)} → R${r+1}`,
                        matrix: A.map(row => [...row])
                    });
                }

                for (let i = 0; i < rows; i++) {
                    if (i !== r && Math.abs(A[i][lead]) > 1e-10) {
                        const factor = A[i][lead];
                        for (let j = 0; j < cols; j++) {
                            A[i][j] -= factor * A[r][j];
                        }

                        const op = factor > 0 
                            ? `R${i+1} - ${formatNumber(factor)}×R${r+1} → R${i+1}`
                            : `R${i+1} + ${formatNumber(-factor)}×R${r+1} → R${i+1}`;

                        steps.push({
                            type: 'eliminate',
                            number: stepNumber++,
                            description: op,
                            matrix: A.map(row => [...row])
                        });
                    }
                }

                lead++;
            }

            return { result: A, steps: steps };
        }

        function interpretSolution(matrix) {
            const rows = matrix.length;
            const cols = matrix[0].length;

            // Check for inconsistency
            for (let i = 0; i < rows; i++) {
                const allZeroCoeffs = matrix[i].slice(0, -1).every(x => Math.abs(x) < 1e-10);
                if (allZeroCoeffs && Math.abs(matrix[i][cols-1]) > 1e-10) {
                    return {
                        type: 'no-solution',
                        message: `Row ${i+1} shows: 0 = ${formatNumber(matrix[i][cols-1])}`,
                        description: 'This is IMPOSSIBLE! The system has NO SOLUTION (Inconsistent)'
                    };
                }
            }

            // Check for infinite solutions
            const zeroRows = matrix.filter(row => row.every(x => Math.abs(x) < 1e-10)).length;
            if (zeroRows > 0) {
                return {
                    type: 'infinite',
                    message: `Found ${zeroRows} zero row(s)`,
                    description: `The system has INFINITE SOLUTIONS with ${zeroRows} free variable(s)`
                };
            }

            // Unique solution
            const solutions = [];
            for (let i = 0; i < Math.min(rows, cols-1); i++) {
                solutions.push({
                    variable: `x${i+1}`,
                    value: formatNumber(matrix[i][cols-1])
                });
            }

            return {
                type: 'unique',
                message: 'Unique Solution Found',
                solutions: solutions
            };
        }

        function solveMatrix() {
            const rowCount = parseInt(document.getElementById('rowCount').value);
            const matrix = [];

            try {
                for (let i = 0; i < rowCount; i++) {
                    const rowInput = document.getElementById(`row${i}`).value.trim();
                    if (!rowInput) {
                        alert(`Row ${i+1} is empty!`);
                        return;
                    }
                    const row = rowInput.split(/\s+/).map(x => parseFloat(x));
                    if (row.some(isNaN)) {
                        alert(`Invalid input in row ${i+1}! Please enter only numbers.`);
                        return;
                    }
                    matrix.push(row);
                }

                // Check all rows have same length
                const lengths = matrix.map(row => row.length);
                if (new Set(lengths).size > 1) {
                    alert('All rows must have the same number of columns!');
                    return;
                }

                currentMatrix = matrix;
                const { result, steps } = rrefWithSteps(matrix);
                const interpretation = interpretSolution(result);

                displayResults(result, steps, interpretation);
                document.getElementById('outputCard').classList.remove('hidden');
                document.getElementById('outputCard').scrollIntoView({ behavior: 'smooth' });

            } catch (error) {
                alert('Error processing matrix: ' + error.message);
            }
        }

        function displayResults(result, steps, interpretation) {
            // Display solution
            const solutionOutput = document.getElementById('solutionOutput');
            let solutionHTML = '';

            if (interpretation.type === 'unique') {
                solutionHTML = `
                    <div class="solution-highlight success">
                        <h3>✅ ${interpretation.message}</h3>
                        ${interpretation.solutions.map(s => 
                            `<p><strong>${s.variable}</strong> = ${s.value}</p>`
                        ).join('')}
                    </div>
                `;
            } else if (interpretation.type === 'no-solution') {
                solutionHTML = `
                    <div class="solution-highlight error">
                        <h3>❌ No Solution</h3>
                        <p><strong>${interpretation.message}</strong></p>
                        <p>${interpretation.description}</p>
                    </div>
                `;
            } else if (interpretation.type === 'infinite') {
                solutionHTML = `
                    <div class="solution-highlight warning">
                        <h3>♾️ Infinite Solutions</h3>
                        <p><strong>${interpretation.message}</strong></p>
                        <p>${interpretation.description}</p>
                    </div>
                `;
            }

            solutionOutput.innerHTML = solutionHTML;

            // Display steps
            const stepsOutput = document.getElementById('stepsOutput');
            let stepsHTML = '';
            
            for (let step of steps) {
                if (step.type === 'initial') {
                    stepsHTML += `<div class="step-item">
                        <div class="step-title">${step.description}</div>
                        <div class="matrix-display">${matrixToString(step.matrix)}</div>
                    </div>`;
                } else {
                    stepsHTML += `<div class="step-item">
                        <div class="step-title">Step ${step.number}: ${step.description}</div>
                        <div class="matrix-display">${matrixToString(step.matrix)}</div>
                    </div>`;
                }
            }

            stepsOutput.innerHTML = stepsHTML;

            // Display final matrix
            const matrixOutput = document.getElementById('matrixOutput');
            matrixOutput.textContent = matrixToString(result);
        }

        function switchTab(tabName) {
            // Remove active class from all tabs and contents
            document.querySelectorAll('.tab').forEach(tab => tab.classList.remove('active'));
            document.querySelectorAll('.tab-content').forEach(content => content.classList.remove('active'));

            // Add active class to selected tab and content
            event.target.classList.add('active');
            document.getElementById(tabName + 'Tab').classList.add('active');
        }

        function clearAll() {
            document.getElementById('matrixRows').innerHTML = '';
            document.getElementById('matrixInputArea').classList.add('hidden');
            document.getElementById('outputCard').classList.add('hidden');
            document.getElementById('rowCount').value = '3';
        }
    </script>
</body>
</html>
