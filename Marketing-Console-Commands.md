This is here so that we can view it without being signed in to Github, because the main LBS repo is private.

```javascript
// Hide the SVGA Settings button
document.querySelector("[x-gui] > :first-child").style.display = "none";

// Hide the LBS header
document.querySelector("#header").style.display = "none";
document.body.style.paddingTop = "0";

// Make a full-size Lesson title. Note that you  might want to tweak the padding and font size based on the length of the title.
document.querySelector("#title").style.padding = "7rem 0";
document.querySelector("#title").style.fontSize = "6em";

// Nicely scroll through a lesson, activating SVGAs as we go. This will take about 10 minutes to scroll through a decently-sized lesson, letting you ramp up in post to over 2000% speed for fast scrolling and down to 100% speed when looking at a single page.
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

// Scroll from one spot to another with nicer ease-out than above
start = window.scrollY
end = 2000
time = 3
LBSTake("Tween")(start, end, time, function(v){window.scrollTo(0,v)})
```