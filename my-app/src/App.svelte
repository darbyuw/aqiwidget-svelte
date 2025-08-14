<script>
  let yesterdayData = {min:51, avg:175, max:200};
  let past7DaysData = {min:21, avg:145, max:295};

  let todayMap = "https://via.placeholder.com/450x350?text=Today+Map";
  let yesterdayMap = "https://via.placeholder.com/450x350?text=Yesterday+Map";
  let currentMap = todayMap;

  function renderAQIBar(min, avg, max) {
    return {
      minPercent: ((min - 0) / 300) * 100,
      avgPercent: ((avg - 0) / 300) * 100,
      maxPercent: ((max - 0) / 300) * 100
    };
  }

  function showToday() {
    currentMap = todayMap;
  }

  function showYesterday() {
    currentMap = yesterdayMap;
  }
</script>

<div class="widget">
  <!-- Left Column -->
  <div class="left-column">
    <h2>Air Quality</h2>
    <hr />

    <!-- Smoke Outlook -->
    <div class="smoke-outlook">
      <img class="logo" src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/US-ForestService-Logo.svg/1200px-US-ForestService-Logo.svg.png" alt="Logo">
      <div class="smoke-text">
        <h3>Smoke Outlook Issued</h3>
        <p>NW New Mexico/SW Colorado</p>
        <p><strong>Forecast Issued:</strong> 8/13/2025 06:55 (PDT)</p>
      </div>
    </div>

    <!-- Yesterday AQI -->
    <div class="aqi-section">
      <h4>Yesterday</h4>
      {#key yesterdayData}
        {#let bar = renderAQIBar(yesterdayData.min, yesterdayData.avg, yesterdayData.max)}
          <div class="aqi-bar-container">
            <div class="aqi-bar"></div>
            <div class="marker min" style={`left:${bar.minPercent}%`}>Min.</div>
            <div class="marker avg" style={`left:${bar.avgPercent}%`}>Average</div>
            <div class="marker max" style={`left:${bar.maxPercent}%`}>Max.</div>
          </div>
          <div class="aqi-values">
            <span>{yesterdayData.min}</span>
            <span>{yesterdayData.avg}</span>
            <span>{yesterdayData.max}</span>
          </div>
        {/let}
      {/key}
    </div>

    <!-- Past 7 Days AQI -->
    <div class="aqi-section">
      <h4>Past 7 Days</h4>
      {#key past7DaysData}
        {#let bar = renderAQIBar(past7DaysData.min, past7DaysData.avg, past7DaysData.max)}
          <div class="aqi-bar-container">
            <div class="aqi-bar"></div>
            <div class="marker min" style={`left:${bar.minPercent}%`}>Min.</div>
            <div class="marker avg" style={`left:${bar.avgPercent}%`}>Average</div>
            <div class="marker max" style={`left:${bar.maxPercent}%`}>Max.</div>
          </div>
          <div class="aqi-values">
            <span>{past7DaysData.min}</span>
            <span>{past7DaysData.avg}</span>
            <span>{past7DaysData.max}</span>
          </div>
        {/let}
      {/key}
    </div>
  </div>

  <!-- Right Column -->
  <div class="right-column">
    <h4>Max Observed NowCast PM2.5</h4>
    <div class="map-container">
      <div class="map-buttons">
        <button on:click={showToday}>Today</button>
        <button on:click={showYesterday}>Yesterday</button>
      </div>
      <img class="map" src={currentMap} alt="Map">
    </div>
    <p class="updated">Updated 2 min ago</p>
  </div>
</div>

<style>
  .widget {
    display: flex;
    gap: 20px;
    width: 960px;
    height: 570px;
    box-sizing: border-box;
  }

  .left-column {
    flex: 1;
    display: flex;
    flex-direction: column;
  }

  .right-column {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  h2 {
    margin: 0;
    font-size: 22px;
  }

  hr {
    margin: 10px 0;
  }

  .smoke-outlook {
    display: flex;
    align-items: center;
    border: 1px solid #ccc;
    border-radius: 8px;
    padding: 10px;
    margin-bottom: 20px;
  }

  .logo {
    width: 60px;
    height: 60px;
    margin-right: 10px;
  }

  .smoke-text h3 {
    margin: 0;
    font-size: 18px;
  }

  .aqi-section {
    margin-bottom: 20px;
  }

  .aqi-bar-container {
    position: relative;
    height: 12px;
    background: linear-gradient(to right, green, yellow, orange, red, purple);
    border-radius: 6px;
    margin: 10px 0;
  }

  .marker {
    position: absolute;
    top: -20px;
    transform: translateX(-50%);
    font-size: 12px;
    white-space: nowrap;
  }

  .aqi-values {
    display: flex;
    justify-content: space-between;
    font-size: 14px;
  }

  .map-container {
    position: relative;
    width: 100%;
    flex: 1;
  }

  .map {
    width: 100%;
    height: auto;
    border-radius: 8px;
  }

  .map-buttons {
    position: absolute;
    top: 10px;
    left: 10px;
    display: flex;
    gap: 10px;
    z-index: 2;
  }

  .map-buttons button {
    background: #ccc;
    border: none;
    padding: 8px 14px;
    border-radius: 6px;
    cursor: pointer;
    font-size: 14px;
  }

  .updated {
    font-size: 12px;
    margin-top: 5px;
    color: #666;
  }
</style>
