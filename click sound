document.addEventListener('DOMContentLoaded', () => {
  const clickSound = document.createElement('audio');
  clickSound.src = 'YOUR_AUDIO.mp3';
  clickSound.preload = 'auto';
  document.body.appendChild(clickSound);

  document.addEventListener('click', () => {
    clickSound.currentTime = 0;
    clickSound.play().catch(e => console.log("Audio blocked by browser", e));
  });
});
