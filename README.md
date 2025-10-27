# weather_now
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Weather Now</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div class="container">
    <h1>🌦 Weather Now</h1>
    <input type="text" id="cityInput" placeholder="Enter city name..." />
    <button onclick="getWeather()">Check Weather</button>
    <div id="weatherResult" class="weather-box"></div>
  </div>

  <script src="script.js"></script>
</body>
</html>
body {
  font-family: 'Poppins', sans-serif;
  background: linear-gradient(to right, #d16ba5, #c777b9, #ba83ca, #aa8fd8, #9a9ae1);
  color: white;
  text-align: center;
  padding-top: 50px;
  height: 100vh;
}

.container {
  background: rgba(255, 255, 255, 0.1);
  padding: 30px;
  border-radius: 20px;
  width: 300px;
  margin: auto;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.2);
}

input {
  width: 80%;
  padding: 10px;
  border: none;
  border-radius: 10px;
  margin-bottom: 15px;
  outline: none;
}

button {
  background-color: #ff6ec7;
  border: none;
  padding: 10px 20px;
  border-radius: 10px;
  color: white;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  background-color: #ff92d0;
}

.weather-box {
  margin-top: 20px;
  font-size: 18px;
}
async function getWeather() {
  const city = document.getElementById("cityInput").value;
  const apiKey = "6104da8f05af33ae3bf00796b748e32e"; // Replace with your OpenWeatherMap API key
  const resultDiv = document.getElementById("weatherResult");

  if (city === "") {
    resultDiv.innerHTML = "<p>Please enter a city name.</p>";
    return;
  }

  try {
    const response = await fetch(
      `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric`
    );
    const data = await response.json();

    if (data.cod === "404") {
      resultDiv.innerHTML = `<p>City not found. Try again!</p>`;
      return;
    }

    resultDiv.innerHTML = `
        <h2>${data.name}, ${data.sys.country}</h2>
        <p>🌡 Temperature: ${data.main.temp} °C</p>
        <p>💧 Humidity: ${data.main.humidity}%</p>
        <p>🌤 Condition: ${data.weather[0].description}</p>
      `;
  } catch (error) {
    resultDiv.innerHTML = "<p>Error fetching weather data.</p>";
  }
}
