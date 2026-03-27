<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Global Data Explorer Dashboard</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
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
            color: #333;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
            color: white;
        }

        .header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
        }

        .controls {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            margin-bottom: 20px;
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
            align-items: center;
        }

        .control-group {
            display: flex;
            flex-direction: column;
            gap: 5px;
        }

        .control-group label {
            font-weight: 600;
            color: #555;
        }

        select, input, button {
            padding: 8px 12px;
            border: 2px solid #ddd;
            border-radius: 5px;
            font-size: 14px;
        }

        button {
            background: #667eea;
            color: white;
            border: none;
            cursor: pointer;
            transition: background 0.3s;
        }

        button:hover {
            background: #5a6fd8;
        }

        .dashboard {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
            gap: 20px;
            margin-bottom: 20px;
        }

        .card {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        .card h3 {
            margin-bottom: 15px;
            color: #667eea;
            border-bottom: 2px solid #f0f0f0;
            padding-bottom: 10px;
        }

        .chart-container {
            position: relative;
            height: 300px;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
        }

        .stat-item {
            text-align: center;
            padding: 15px;
            background: #f8f9fa;
            border-radius: 8px;
        }

        .stat-value {
            font-size: 1.5rem;
            font-weight: bold;
            color: #667eea;
        }

        .stat-label {
            font-size: 0.9rem;
            color: #666;
            margin-top: 5px;
        }

        .comparison {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            margin-bottom: 20px;
        }

        .country-selector {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .loading {
            text-align: center;
            padding: 20px;
            color: #666;
        }

        .error {
            background: #fee;
            color: #c33;
            padding: 10px;
            border-radius: 5px;
            margin: 10px 0;
        }

        .export-section {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            text-align: center;
        }

        @media (max-width: 768px) {
            .controls {
                flex-direction: column;
                align-items: stretch;
            }
            
            .dashboard {
                grid-template-columns: 1fr;
            }
            
            .country-selector {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🌍 Global Data Explorer Dashboard</h1>
            <p>Explore worldwide statistics across population, economy, climate, education, and health</p>
        </div>

        <div class="controls">
            <div class="control-group">
                <label for="countrySelect">Select Country:</label>
                <select id="countrySelect">
                    <option value="">Choose a country...</option>
                </select>
            </div>
            <div class="control-group">
                <label for="dataType">Data Category:</label>
                <select id="dataType">
                    <option value="overview">Overview</option>
                    <option value="economy">Economy</option>
                    <option value="climate">Climate</option>
                    <option value="education">Education</option>
                    <option value="health">Health</option>
                </select>
            </div>
            <button onclick="loadCountryData()">Load Data</button>
            <button onclick="showComparison()">Compare Countries</button>
        </div>

        <div id="mainDashboard" class="dashboard">
            <div class="card">
                <h3>📊 Country Overview</h3>
                <div id="overviewStats" class="stats-grid">
                    <div class="loading">Select a country to view data</div>
                </div>
            </div>

            <div class="card">
                <h3>📈 Economic Indicators</h3>
                <div class="chart-container">
                    <canvas id="economyChart"></canvas>
                </div>
            </div>

            <div class="card">
                <h3>🌡️ Climate Data</h3>
                <div id="climateData" class="stats-grid">
                    <div class="loading">Loading climate data...</div>
                </div>
            </div>

            <div class="card">
                <h3>🎓 Education Statistics</h3>
                <div class="chart-container">
                    <canvas id="educationChart"></canvas>
                </div>
            </div>
        </div>

        <div id="comparisonSection" class="comparison" style="display: none;">
            <h3>🔄 Country Comparison</h3>
            <div class="country-selector">
                <select id="country1Select">
                    <option value="">Select first country...</option>
                </select>
                <select id="country2Select">
                    <option value="">Select second country...</option>
                </select>
                <button onclick="compareCountries()">Compare</button>
            </div>
            <div class="chart-container">
                <canvas id="comparisonChart"></canvas>
            </div>
        </div>

        <div class="export-section">
            <h3>📄 Export Reports</h3>
            <button onclick="exportToPDF()">Export to PDF</button>
            <button onclick="exportToCSV()">Export to CSV</button>
            <button onclick="exportToJSON()">Export to JSON</button>
        </div>
    </div>

    <script>
        // Global variables
        let countries = [];
        let currentCountryData = {};
        let charts = {};

        // API Configuration
        const APIs = {
            countries: 'https://restcountries.com/v3.1',
            worldBank: 'https://api.worldbank.org/v2',
            weather: 'https://api.openweathermap.org/data/2.5',
            // Note: Replace with actual API keys
            weatherKey: 'YOUR_OPENWEATHER_API_KEY'
        };

        // Initialize dashboard
        async function initDashboard() {
            try {
                await loadCountries();
                setupCharts();
            } catch (error) {
                showError('Failed to initialize dashboard: ' + error.message);
            }
        }

        // Load countries list
        async function loadCountries() {
            try {
                const response = await axios.get(`${APIs.countries}/all?fields=name,cca2,population,region`);
                countries = response.data.sort((a, b) => a.name.common.localeCompare(b.name.common));
                
                const selects = ['countrySelect', 'country1Select', 'country2Select'];
                selects.forEach(selectId => {
                    const select = document.getElementById(selectId);
                    select.innerHTML = '<option value="">Choose a country...</option>';
                    countries.forEach(country => {
                        const option = document.createElement('option');
                        option.value = country.cca2;
                        option.textContent = country.name.common;
                        select.appendChild(option);
                    });
                });
            } catch (error) {
                showError('Failed to load countries: ' + error.message);
            }
        }

        // Load country data
        async function loadCountryData() {
            const countryCode = document.getElementById('countrySelect').value;
            if (!countryCode) {
                showError('Please select a country');
                return;
            }

            try {
                showLoading();
                const countryInfo = await getCountryInfo(countryCode);
                const economicData = await getEconomicData(countryCode);
                const climateData = await getClimateData(countryInfo.name.common);
                
                currentCountryData = {
                    info: countryInfo,
                    economy: economicData,
                    climate: climateData
                };

                updateOverview(countryInfo);
                updateEconomyChart(economicData);
                updateClimateData(climateData);
                updateEducationChart(countryCode);
                
            } catch (error) {
                showError('Failed to load country data: ' + error.message);
            }
        }

        // Get country information
        async function getCountryInfo(countryCode) {
            const response = await axios.get(`${APIs.countries}/alpha/${countryCode}`);
            return response.data[0];
        }

        // Get economic data (mock data for demo)
        async function getEconomicData(countryCode) {
            // In a real implementation, this would call World Bank API
            return {
                gdp: Math.random() * 1000000000000,
                gdpPerCapita: Math.random() * 50000,
                inflation: Math.random() * 10,
                unemployment: Math.random() * 15,
                exports: Math.random() * 500000000000,
                imports: Math.random() * 500000000000
            };
        }

        // Get climate data (mock data for demo)
        async function getClimateData(countryName) {
            // In a real implementation, this would call OpenWeatherMap API
            return {
                temperature: Math.random() * 40 - 10,
                humidity: Math.random() * 100,
                precipitation: Math.random() * 2000,
                windSpeed: Math.random() * 30
            };
        }

        // Update overview section
        function updateOverview(countryInfo) {
            const overviewStats = document.getElementById('overviewStats');
            overviewStats.innerHTML = `
                <div class="stat-item">
                    <div class="stat-value">${(countryInfo.population / 1000000).toFixed(1)}M</div>
                    <div class="stat-label">Population</div>
                </div>
                <div class="stat-item">
                    <div class="stat-value">${countryInfo.area?.toLocaleString() || 'N/A'}</div>
                    <div class="stat-label">Area (km²)</div>
                </div>
                <div class="stat-item">
                    <div class="stat-value">${countryInfo.region}</div>
                    <div class="stat-label">Region</div>
                </div>
                <div class="stat-item">
                    <div class="stat-value">${countryInfo.capital?.[0] || 'N/A'}</div>
                    <div class="stat-label">Capital</div>
                </div>
            `;
        }

        // Update economy chart
        function updateEconomyChart(economicData) {
            const ctx = document.getElementById('economyChart').getContext('2d');
            
            if (charts.economy) {
                charts.economy.destroy();
            }

            charts.economy = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: ['GDP (Billions)', 'GDP per Capita', 'Inflation %', 'Unemployment %'],
                    datasets: [{
                        label: 'Economic Indicators',
                        data: [
                            economicData.gdp / 1000000000,
                            economicData.gdpPerCapita,
                            economicData.inflation,
                            economicData.unemployment
                        ],
                        backgroundColor: [
                            'rgba(102, 126, 234, 0.8)',
                            'rgba(118, 75, 162, 0.8)',
                            'rgba(255, 99, 132, 0.8)',
                            'rgba(255, 159, 64, 0.8)'
                        ]
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        y: {
                            beginAtZero: true
                        }
                    }
                }
            });
        }

        // Update climate data
        function updateClimateData(climateData) {
            const climateDiv = document.getElementById('climateData');
            climateDiv.innerHTML = `
                <div class="stat-item">
                    <div class="stat-value">${climateData.temperature.toFixed(1)}°C</div>
                    <div class="stat-label">Avg Temperature</div>
                </div>
                <div class="stat-item">
                    <div class="stat-value">${climateData.humidity.toFixed(0)}%</div>
                    <div class="stat-label">Humidity</div>
                </div>
                <div class="stat-item">
                    <div class="stat-value">${climateData.precipitation.toFixed(0)}mm</div>
                    <div class="stat-label">Annual Precipitation</div>
                </div>
                <div class="stat-item">
                    <div class="stat-value">${climateData.windSpeed.toFixed(1)} m/s</div>
                    <div class="stat-label">Wind Speed</div>
                </div>
            `;
        }

        // Update education chart (mock data)
        function updateEducationChart(countryCode) {
            const ctx = document.getElementById('educationChart').getContext('2d');
            
            if (charts.education) {
                charts.education.destroy();
            }

            // Mock education data
            const educationData = {
                literacy: Math.random() * 100,
                primaryEnrollment: Math.random() * 100,
                secondaryEnrollment: Math.random() * 100,
                tertiaryEnrollment: Math.random() * 100
            };

            charts.education = new Chart(ctx, {
                type: 'doughnut',
                data: {
                    labels: ['Literacy Rate', 'Primary Enrollment', 'Secondary Enrollment', 'Tertiary Enrollment'],
                    datasets: [{
                        data: [
                            educationData.literacy,
                            educationData.primaryEnrollment,
                            educationData.secondaryEnrollment,
                            educationData.tertiaryEnrollment
                        ],
                        backgroundColor: [
                            'rgba(102, 126, 234, 0.8)',
                            'rgba(118, 75, 162, 0.8)',
                            'rgba(255, 99, 132, 0.8)',
                            'rgba(255, 159, 64, 0.8)'
                        ]
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false
                }
            });
        }

        // Show comparison section
        function showComparison() {
            document.getElementById('comparisonSection').style.display = 'block';
        }

        // Compare countries
        async function compareCountries() {
            const country1Code = document.getElementById('country1Select').value;
            const country2Code = document.getElementById('country2Select').value;

            if (!country1Code || !country2Code) {
                showError('Please select both countries for comparison');
                return;
            }

            try {
                const country1Data = await getCountryInfo(country1Code);
                const country2Data = await getCountryInfo(country2Code);
                const economy1 = await getEconomicData(country1Code);
                const economy2 = await getEconomicData(country2Code);

                updateComparisonChart(country1Data, country2Data, economy1, economy2);
            } catch (error) {
                showError('Failed to compare countries: ' + error.message);
            }
        }

        // Update comparison chart
        function updateComparisonChart(country1, country2, economy1, economy2) {
            const ctx = document.getElementById('comparisonChart').getContext('2d');
            
            if (charts.comparison) {
                charts.comparison.destroy();
            }

            charts.comparison = new Chart(ctx, {
                type: 'radar',
                data: {
                    labels: ['Population (M)', 'Area (1000 km²)', 'GDP (B)', 'GDP per Capita (K)', 'Inflation %'],
                    datasets: [{
                        label: country1.name.common,
                        data: [
                            country1.population / 1000000,
                            (country1.area || 0) / 1000,
                            economy1.gdp / 1000000000,
                            economy1.gdpPerCapita / 1000,
                            economy1.inflation
                        ],
                        backgroundColor: 'rgba(102, 126, 234, 0.2)',
                        borderColor: 'rgba(102, 126, 234, 1)',
                        pointBackgroundColor: 'rgba(102, 126, 234, 1)'
                    }, {
                        label: country2.name.common,
                        data: [
                            country2.population / 1000000,
                            (country2.area || 0) / 1000,
                            economy2.gdp / 1000000000,
                            economy2.gdpPerCapita / 1000,
                            economy2.inflation
                        ],
                        backgroundColor: 'rgba(118, 75, 162, 0.2)',
                        borderColor: 'rgba(118, 75, 162, 1)',
                        pointBackgroundColor: 'rgba(118, 75, 162, 1)'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        r: {
                            beginAtZero: true
                        }
                    }
                }
            });
        }

        // Setup initial charts
        function setupCharts() {
            // Initialize empty charts
            const chartConfigs = [
                { id: 'economyChart', type: 'bar' },
                { id: 'educationChart', type: 'doughnut' },
                { id: 'comparisonChart', type: 'radar' }
            ];

            chartConfigs.forEach(config => {
                const ctx = document.getElementById(config.id).getContext('2d');
                charts[config.id.replace('Chart', '')] = new Chart(ctx, {
                    type: config.type,
                    data: { labels: [], datasets: [] },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false
                    }
                });
            });
        }

        // Export functions
        function exportToPDF() {
            // Mock PDF export
            alert('PDF export functionality would be implemented with libraries like jsPDF');
        }

        function exportToCSV() {
            if (!currentCountryData.info) {
                showError('No data to export. Please load country data first.');
                return;
            }

            const csvData = [
                ['Metric', 'Value'],
                ['Country', currentCountryData.info.name.common],
                ['Population', currentCountryData.info.population],
                ['Area', currentCountryData.info.area || 'N/A'],
                ['Region', currentCountryData.info.region],
                ['Capital', currentCountryData.info.capital?.[0] || 'N/A'],
                ['GDP', currentCountryData.economy.gdp],
                ['GDP per Capita', currentCountryData.economy.gdpPerCapita],
                ['Temperature', currentCountryData.climate.temperature]
            ];

            const csvContent = csvData.map(row => row.join(',')).join('\n');
            downloadFile(csvContent, 'country-data.csv', 'text/csv');
        }

        function exportToJSON() {
            if (!currentCountryData.info) {
                showError('No data to export. Please load country data first.');
                return;
            }

            const jsonContent = JSON.stringify(currentCountryData, null, 2);
            downloadFile(jsonContent, 'country-data.json', 'application/json');
        }

        // Utility functions
        function downloadFile(content, filename, contentType) {
            const blob = new Blob([content], { type: contentType });
            const url = window.URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            window.URL.revokeObjectURL(url);
        }

        function showLoading() {
            document.getElementById('overviewStats').innerHTML = '<div class="loading">Loading data...</div>';
        }

        function showError(message) {
            const errorDiv = document.createElement('div');
            errorDiv.className = 'error';
            errorDiv.textContent = message;
            document.querySelector('.container').insertBefore(errorDiv, document.querySelector('.dashboard'));
            setTimeout(() => errorDiv.remove(), 5000);
        }

        // Initialize dashboard when page loads
        document.addEventListener('DOMContentLoaded', initDashboard);
    </script>
</body>
</html>
