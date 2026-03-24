<script>
  import { onMount } from 'svelte';

  import backgroundImage from '../background.png';
  import astronautSprite from '../astro-sprite.png';
  import unicornSprite from '../unicorn-sprite.png';

  const STEP = 10;
  const TOP_PADDING = 8;
  const TRACK_BOTTOM_PADDING = 20;
  const START_HEIGHT_OFFSET = 80;
  const UNICORN_TRACK_RATIO = 0.70;
  const ASTRONAUT_TRACK_RATIO = 0.30;
  const SPRITE_SIZE = 216;
  const SPRITE_FRAMES = 4;
  const FRAME_INTERVAL_MS = 120;

  let maxMove = 0;
  let trackHeight = window.innerHeight;
  let unicornTrackLeft = window.innerWidth * UNICORN_TRACK_RATIO;
  let astronautTrackLeft = window.innerWidth * ASTRONAUT_TRACK_RATIO;
  let trackBottom = TRACK_BOTTOM_PADDING;
  let backgroundNaturalWidth = 1;
  let backgroundNaturalHeight = 1;
  let astronautMove = START_HEIGHT_OFFSET;
  let unicornMove = START_HEIGHT_OFFSET;
  let astronautFrame = 0;
  let unicornFrame = 2;
  let winner = '';

  const updateMaxMove = () => {
    maxMove = Math.max(0, trackHeight - SPRITE_SIZE - TOP_PADDING - TRACK_BOTTOM_PADDING);
    astronautMove = Math.min(astronautMove, maxMove);
    unicornMove = Math.min(unicornMove, maxMove);

    if (!winner && maxMove > 0) {
      if (astronautMove >= maxMove && unicornMove >= maxMove) {
        winner = 'Tie!';
      } else if (astronautMove >= maxMove) {
        winner = 'Astronaut wins!';
      } else if (unicornMove >= maxMove) {
        winner = 'Unicorn wins!';
      }
    }
  };

  const updateTrackLayout = () => {
    const viewportWidth = window.innerWidth;
    const viewportHeight = window.innerHeight;
    const imageAspectRatio = backgroundNaturalWidth / backgroundNaturalHeight;
    const viewportAspectRatio = viewportWidth / viewportHeight;

    let renderedWidth;
    let renderedHeight;

    if (viewportAspectRatio > imageAspectRatio) {
      renderedHeight = viewportHeight;
      renderedWidth = renderedHeight * imageAspectRatio;
    } else {
      renderedWidth = viewportWidth;
      renderedHeight = renderedWidth / imageAspectRatio;
    }

    const renderedLeft = (viewportWidth - renderedWidth) / 2;
    const renderedTop = (viewportHeight - renderedHeight) / 2;
    const backgroundBottomInset = viewportHeight - (renderedTop + renderedHeight);

    trackHeight = renderedHeight;
    unicornTrackLeft = renderedLeft + renderedWidth * UNICORN_TRACK_RATIO;
    astronautTrackLeft = renderedLeft + renderedWidth * ASTRONAUT_TRACK_RATIO;
    trackBottom = backgroundBottomInset + TRACK_BOTTOM_PADDING;

    updateMaxMove();
  };

  const handleKeyDown = (event) => {
    if (winner || event.repeat || maxMove <= 0) {
      return;
    }

    const key = event.key.toLowerCase();

    if (key === 'a') {
      astronautMove = Math.min(astronautMove + STEP, maxMove);
    } else if (key === 'l') {
      unicornMove = Math.min(unicornMove + STEP, maxMove);
    } else {
      return;
    }

    if (astronautMove >= maxMove && unicornMove >= maxMove) {
      winner = 'Tie!';
    } else if (astronautMove >= maxMove) {
      winner = 'Astronaut wins!';
    } else if (unicornMove >= maxMove) {
      winner = 'Unicorn wins!';
    }
  };

  const resetGame = () => {
    winner = '';
    astronautMove = Math.min(START_HEIGHT_OFFSET, maxMove);
    unicornMove = Math.min(START_HEIGHT_OFFSET, maxMove);
  };

  onMount(() => {
    const background = new Image();
    const applyBackgroundDimensions = () => {
      backgroundNaturalWidth = background.naturalWidth || 1;
      backgroundNaturalHeight = background.naturalHeight || 1;
      updateTrackLayout();
    };

    background.src = backgroundImage;

    if (background.complete && background.naturalWidth > 0) {
      applyBackgroundDimensions();
    } else {
      background.addEventListener('load', applyBackgroundDimensions);
    }

    updateTrackLayout();

    const animationTimer = setInterval(() => {
      astronautFrame = (astronautFrame + 1) % SPRITE_FRAMES;
      unicornFrame = (unicornFrame + 1) % SPRITE_FRAMES;
    }, FRAME_INTERVAL_MS);

    return () => {
      background.removeEventListener('load', applyBackgroundDimensions);
      clearInterval(animationTimer);
    };
  });
</script>

<svelte:window on:resize={updateTrackLayout} on:keydown={handleKeyDown} />

<main class="game" style={`background-image: url('${backgroundImage}')`}>
  <div class="hud">
    <h1>Astrocorn</h1>
    <p>Player 1 (Astronaut): A &nbsp;|&nbsp; Player 2 (Unicorn): L</p>
    {#if winner}
      <div class="winner">{winner}</div>
      <button on:click={resetGame}>Play again</button>
    {/if}
  </div>

  <div
    class="racer racer-unicorn"
    style={`left: ${unicornTrackLeft}px; bottom: ${trackBottom}px; transform: translate(-50%, -${unicornMove}px)`}
  >
    <div class="sprite-viewport" role="img" aria-label="Unicorn racer" style={`width: ${SPRITE_SIZE}px; height: ${SPRITE_SIZE}px;`}>
      <img
        class="sprite-strip"
        src={unicornSprite}
        alt=""
        aria-hidden="true"
        draggable="false"
        style={`transform: translateY(-${unicornFrame * 25}%);`}
      />
    </div>
  </div>

  <div
    class="racer racer-astronaut"
    style={`left: ${astronautTrackLeft}px; bottom: ${trackBottom}px; transform: translate(-50%, -${astronautMove}px)`}
  >
    <div class="sprite-viewport" role="img" aria-label="Astronaut racer" style={`width: ${SPRITE_SIZE}px; height: ${SPRITE_SIZE}px;`}>
      <img
        class="sprite-strip"
        src={astronautSprite}
        alt=""
        aria-hidden="true"
        draggable="false"
        style={`transform: translateY(-${astronautFrame * 25}%);`}
      />
    </div>
  </div>
</main>

<style>
  .game {
    position: relative;
    width: 100vw;
    height: 100vh;
    overflow: hidden;
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
    background-color: #000;
    user-select: none;
  }

  .hud {
    position: absolute;
    top: 1rem;
    left: 50%;
    transform: translateX(-50%);
    text-align: center;
    color: white;
    text-shadow: 0 2px 8px rgba(0, 0, 0, 0.8);
    z-index: 2;
  }

  .hud h1 {
    margin: 0;
    font-size: 2rem;
  }

  .hud p {
    margin: 0.4rem 0;
    font-weight: 600;
  }

  .winner {
    margin-top: 0.6rem;
    font-size: 1.2rem;
    font-weight: 700;
  }

  button {
    margin-top: 0.6rem;
    border: none;
    border-radius: 8px;
    padding: 0.5rem 1rem;
    font-weight: 600;
    cursor: pointer;
  }

  .racer {
    position: absolute;
    z-index: 1;
    will-change: transform;
  }

  .sprite-viewport {
    overflow: hidden;
    position: relative;
  }

  .sprite-strip {
    width: 100%;
    height: 400%;
    display: block;
    object-fit: fill;
    will-change: transform;
  }
</style>
