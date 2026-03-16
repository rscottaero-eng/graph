# graph

<!DOCTYPE html>
<html>
<head>
    <title>Basic Plotly Graph</title>
    <!-- Include the Plotly.js library from a CDN -->
    <script src="https://cdn.plot.ly"></script>
</head>
<body>

    <!-- Div element where the graph will be rendered -->
    <div id="myDiv" style="width: 600px; height: 400px;"></div>

    <script>
        // Data for the chart
        var trace1 = {
            x: [1, 2, 3, 4],
            y: [10, 15, 13, 17],
            mode: 'markers', // Can be 'lines', 'markers', 'lines+markers'
            type: 'scatter',
            name: 'Trace 1'
        };

        var trace2 = {
            x: [1, 2, 3, 4],
            y: [16, 5, 11, 9],
            mode: 'lines',
            type: 'scatter',
            name: 'Trace 2'
        };

        var data = [trace1, trace2];

        // Layout of the chart
        var layout = {
            title: 'A Basic Plotly Graph',
            xaxis: {
                title: 'X Axis'
            },
            yaxis: {
                title: 'Y Axis'
            }
        };

        // Render the plot in the div with id "myDiv"
        Plotly.newPlot('myDiv', data, layout);
    </script>

</body>
</html>
