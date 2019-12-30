```
window._scroll = 0;
window._scrollSpeed = 0;
function tick(){
  window._scrollSpeed += 0.003;
  window._scrollSpeed = Math.min(1, window._scrollSpeed);
  window._scroll += window._scrollSpeed;
  window.scrollTo(0, window._scroll)
  requestAnimationFrame(tick);
};
requestAnimationFrame(tick);
```