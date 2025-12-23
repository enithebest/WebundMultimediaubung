<script>
  let videoEl;
  let volume = 1;
  let isPlaying = false;
  let currentTime = 0;
  let duration = 0;
  let isMuted = false;
  let playbackRate = 1;

  const rows = [
    { title: "Trending Now", count: 10 },
  ];

  function togglePlay() {
    if (videoEl.paused) {
      videoEl.play();
      isPlaying = true;
    } else {
      videoEl.pause();
      isPlaying = false;
    }
  }

  function enterFullscreen() {
    if (videoEl.requestFullscreen) videoEl.requestFullscreen();
  }

  function onVolumeChange(event) {
    volume = event.target.value;
    videoEl.volume = volume;
  }

  function onSeek(event) {
    const seekTime = (event.target.value / 100) * duration;
    videoEl.currentTime = seekTime;
  }

  function toggleMute() {
    isMuted = !isMuted;
    videoEl.muted = isMuted;
  }

  function changeSpeed(event) {
    playbackRate = parseFloat(event.target.value);
    videoEl.playbackRate = playbackRate;
  }

  function skipForward() {
    videoEl.currentTime += 10;
  }

  function skipBackward() {
    videoEl.currentTime -= 10;
  }

  function formatTime(seconds) {
    const mins = Math.floor(seconds / 60);
    const secs = Math.floor(seconds % 60);
    return `${mins}:${secs.toString().padStart(2, '0')}`;
  }

  function onTimeUpdate() {
    currentTime = videoEl.currentTime;
    duration = videoEl.duration;
  }

  function onLoadedMetadata() {
    duration = videoEl.duration;
  }
</script>

<svelte:head>
  <title>Netflix</title>
</svelte:head>

<style>
  :global(*) {
    box-sizing: border-box;
  }

  :global(body) {
    margin: 0;
    background: #141414;
    color: #fff;
    font-family: "Avenir Next", "Futura", "Franklin Gothic Medium", "Trebuchet MS", sans-serif;
  }

  :global(a) {
    color: inherit;
    text-decoration: none;
  }

  :global(::-webkit-scrollbar) {
    height: 6px;
  }

  :global(::-webkit-scrollbar-thumb) {
    background: #2d2d2d;
    border-radius: 999px;
  }

  .netflix {
    min-height: 100vh;
    background: radial-gradient(circle at 20% 20%, rgba(229, 9, 20, 0.25), rgba(20, 20, 20, 0.2) 40%, #141414 70%);
    padding-bottom: 60px;
  }

  .top-bar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    padding: 18px 48px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: linear-gradient(180deg, rgba(20, 20, 20, 0.95), rgba(20, 20, 20, 0.2));
    z-index: 10;
  }

  .logo {
    font-family: "Impact", "Haettenschweiler", "Franklin Gothic Heavy", sans-serif;
    font-size: 32px;
    letter-spacing: 4px;
    color: #e50914;
  }

  .nav-links {
    display: flex;
    gap: 18px;
    font-size: 14px;
    text-transform: uppercase;
    letter-spacing: 1px;
  }

  .nav-links a {
    opacity: 0.7;
    transition: opacity 0.2s ease;
  }

  .nav-links a.active,
  .nav-links a:hover {
    opacity: 1;
  }

  .top-actions {
    display: flex;
    align-items: center;
    gap: 14px;
    font-size: 12px;
    text-transform: uppercase;
    letter-spacing: 1px;
  }

  .profile {
    width: 32px;
    height: 32px;
    border-radius: 6px;
    background: linear-gradient(135deg, #e50914, #8c070d);
    border: 1px solid rgba(255, 255, 255, 0.15);
  }

  .hero {
    position: relative;
    min-height: 78vh;
    display: flex;
    align-items: flex-end;
    padding: 180px 48px 100px;
    overflow: hidden;
  }

  .hero-media {
    position: absolute;
    inset: 0;
  }

  .hero-media video {
    width: 100%;
    height: 100%;
    object-fit: cover;
    filter: saturate(1.1) contrast(1.15) brightness(0.7);
  }

  .hero-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(90deg, rgba(20, 20, 20, 0.95), rgba(20, 20, 20, 0.45) 50%, rgba(20, 20, 20, 0.1)),
      linear-gradient(0deg, rgba(20, 20, 20, 0.95) 0%, rgba(20, 20, 20, 0.35) 55%, rgba(20, 20, 20, 0.1) 100%);
  }

  .hero-content {
    position: relative;
    z-index: 2;
    max-width: 560px;
  }

  .series-tag {
    font-size: 12px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: rgba(255, 255, 255, 0.7);
  }

  .hero-title {
    font-size: 58px;
    margin: 10px 0 6px;
    letter-spacing: 2px;
    font-family: "Franklin Gothic Heavy", "Impact", sans-serif;
  }

  .hero-meta {
    font-size: 14px;
    color: rgba(255, 255, 255, 0.7);
    margin-bottom: 18px;
  }

  .hero-synopsis {
    font-size: 16px;
    line-height: 1.5;
    margin-bottom: 26px;
  }

  .hero-buttons {
    display: flex;
    gap: 12px;
    margin-bottom: 22px;
  }

  .btn {
    padding: 12px 26px;
    border-radius: 4px;
    border: none;
    font-weight: 600;
    letter-spacing: 0.5px;
    cursor: pointer;
  }

  .btn-play {
    background: #fff;
    color: #111;
  }

  .btn-info {
    background: rgba(109, 109, 110, 0.6);
    color: #fff;
  }

  .btn-info:hover {
    background: rgba(109, 109, 110, 0.85);
  }

  .player-controls {
    display: flex;
    align-items: center;
    gap: 16px;
    padding: 12px 16px;
    border-radius: 6px;
    background: rgba(20, 20, 20, 0.65);
    backdrop-filter: blur(8px);
    font-size: 12px;
    text-transform: uppercase;
    letter-spacing: 1px;
  }

  .player-controls button {
    padding: 8px 14px;
    background: rgba(255, 255, 255, 0.12);
    color: #fff;
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 4px;
    cursor: pointer;
  }

  .player-controls button:hover {
    background: rgba(255, 255, 255, 0.25);
  }

  .player-controls label {
    margin-right: 6px;
  }

  .player-controls input[type="range"] {
    width: 140px;
    accent-color: #e50914;
  }

  .player-controls select {
    background: rgba(255, 255, 255, 0.12);
    color: #fff;
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 4px;
    padding: 4px 8px;
    font-size: 12px;
  }

  .time-display {
    font-size: 12px;
    color: rgba(255, 255, 255, 0.8);
    white-space: nowrap;
  }

  .progress-container {
    margin-top: 10px;
    padding: 0 16px;
  }

  .progress-bar {
    width: 100%;
    height: 6px;
    background: rgba(255, 255, 255, 0.2);
    border-radius: 3px;
    accent-color: #e50914;
    cursor: pointer;
  }

  .rows {
    position: relative;
    z-index: 2;
    padding: 0 48px;
    margin-top: -60px;
  }

  .row {
    margin-top: 26px;
  }

  .row h2 {
    font-size: 16px;
    letter-spacing: 1px;
    text-transform: uppercase;
    margin: 0 0 10px;
  }

  .row-cards {
    display: grid;
    grid-auto-flow: column;
    grid-auto-columns: minmax(180px, 1fr);
    gap: 12px;
    overflow-x: auto;
    padding-bottom: 10px;
    scroll-snap-type: x mandatory;
  }

  .card {
    height: 110px;
    border-radius: 6px;
    background: linear-gradient(135deg, #2c2c2c, #161616);
    position: relative;
    overflow: hidden;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
    scroll-snap-align: start;
  }

  .card::before {
    content: "";
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(229, 9, 20, 0.2), transparent 60%);
    opacity: 0.7;
  }

  .card::after {
    content: "";
    position: absolute;
    inset: 0;
    border: 1px solid rgba(255, 255, 255, 0.06);
  }

  .card:hover {
    transform: scale(1.08);
    box-shadow: 0 20px 35px rgba(0, 0, 0, 0.55);
    z-index: 2;
  }

  @media (max-width: 900px) {
    .top-bar {
      padding: 16px 20px;
    }

    .nav-links {
      display: none;
    }

    .hero {
      padding: 140px 20px 80px;
    }

    .hero-title {
      font-size: 42px;
    }

    .rows {
      padding: 0 20px;
    }
  }

  @media (max-width: 600px) {
    .hero {
      min-height: 70vh;
    }

    .hero-buttons {
      flex-direction: column;
      align-items: stretch;
    }

    .player-controls {
      flex-direction: column;
      align-items: flex-start;
      gap: 8px;
    }

    .player-controls input[type="range"] {
      width: 100%;
    }

    .progress-container {
      padding: 0 20px;
    }

    .row-cards {
      grid-auto-columns: minmax(140px, 1fr);
    }
  }
</style>

<div class="netflix">
  <header class="top-bar">
    <div class="logo">NETFLIX</div>
    <nav class="nav-links">
      <a class="active" href="/">Home</a>
      <a href="/">TV Shows</a>
      <a href="/">Movies</a>
      <a href="/">New & Popular</a>
      <a href="/">My List</a>
    </nav>
    <div class="top-actions">
      <span>Kids</span>
      <div class="profile" aria-hidden="true"></div>
    </div>
  </header>

  <section class="hero">
    <div class="hero-media">
      <!-- svelte-ignore a11y_media_has_caption -->
      <video bind:this={videoEl} src="0001-0140.mp4" on:timeupdate={onTimeUpdate} on:loadedmetadata={onLoadedMetadata}></video>
      <div class="hero-overlay"></div>
    </div>

    <div class="hero-content">
      <div class="series-tag">Netflix Original</div>
      <div class="hero-title">Midnight Drift</div>
      <div class="hero-meta">2024 | 16+ | 1 Season</div>
      <div class="hero-synopsis">
        A neon-soaked thriller where the night never ends and every track leads to a new secret.
      </div>
      <div class="hero-buttons">
        <button class="btn btn-play" on:click={togglePlay}>
          {isPlaying ? "Pause" : "Play"}
        </button>
        <button class="btn btn-info">More Info</button>
      </div>
      <div class="player-controls">
        <button on:click={skipBackward}>⏪ 10s</button>
        <button on:click={togglePlay}>
          {isPlaying ? "⏸️" : "▶️"}
        </button>
        <button on:click={skipForward}>⏩ 10s</button>
        <button on:click={toggleMute}>
          {isMuted ? "🔇" : "🔊"}
        </button>
        <label for="volume">Vol</label>
        <input
          id="volume"
          type="range"
          min="0"
          max="1"
          step="0.05"
          bind:value={volume}
          on:input={onVolumeChange}
        />
        <label for="speed">Speed</label>
        <select id="speed" bind:value={playbackRate} on:change={changeSpeed}>
          <option value="0.5">0.5x</option>
          <option value="1">1x</option>
          <option value="1.25">1.25x</option>
          <option value="1.5">1.5x</option>
          <option value="2">2x</option>
        </select>
        <div class="time-display">
          {formatTime(currentTime)} / {formatTime(duration)}
        </div>
        <button on:click={enterFullscreen}>⛶</button>
      </div>
      <div class="progress-container">
        <input
          type="range"
          min="0"
          max="100"
          value={(currentTime / duration) * 100 || 0}
          on:input={onSeek}
          class="progress-bar"
        />
      </div>
    </div>
  </section>

  <section class="rows">
    {#each rows as row}
      <div class="row">
        <h2>{row.title}</h2>
        <div class="row-cards">
          {#each Array(row.count) as _, i}
            <div class="card" style={`--index:${i}`}></div>
          {/each}
        </div>
      </div>
    {/each}
  </section>
</div>
