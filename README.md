# ScanSeq JS - turning visuals into audio !

## 1. Project Overview
This is an interactive web app that allows you to use your own webcam to make music. It captures live video, detects movement and converts the visuals into sound.

This project doesnt exactly solve a tradional real-world problem but i still think it is pretty useful as it is designed for creative and interactive pruposes. i picked it because of my personal interest in whimsical sites as they inspire me to not give up on the small artistic aspects of life, and find the intersection of art and tech especially fascinating. It demonstrats how human movement can be converted into music, which is useful for:
- learning real-time systems (audio to visual)
- interactive installation art
- creative coding experiments that explore a more cozy side of tech

This would be typically used by artists, designers and web developers or anyone curious about the intersection of art and technology. Or even just kids as a passion project shown to introduce them into the cool things coding can create! Maybe even blind people, who can interact with the website by hearing the different soudns of the notes, making it an accessibility including site.

## 2. Repository Structure

<img width="2871" height="1541" alt="image" src="https://github.com/user-attachments/assets/052c611e-c803-405d-9b60-4f47b91f1dbd" />

### js/
- script.js- handles core logic like webcam capture, motion detection, triggering sounds (event listeners)
- p5.min.js- javascript library used for graphics, webcam handling
- p5.dom.min.js- extension of p5.js for interacting with HTML elements and webcam input
- Tone.js- library used for audio synthesis
- Tone.js.map- source map file used for debugging

### css/
- main.css- contains styling files for layout, colours font

### index.html
- it sets up the webpage and starts the whole application. opening this file runs the project.

### readme.md 
- containts documentation of the project, like how my readme contains documentation of my exploration of the project

### capture.jpg
- a preview img that shows what the project looks like

### privacypolicy.html
- explains that webcam data is processed locally and not stored

## 3. Tech Stack
- HTML, CSS, Javascript
- p5.js- for canvas rendering, animation loop, webcam capture
- Tone.js- generating musical notes, audio effects
- no backend or db is used, entire proj runs in browser

## Working

#### 1. Webcam Capture (input)
```
capture = createCapture(VIDEO);
capture.size(320, 240);
```

#### 2. Reading Pixel (haha) Data
```
capture.loadPixels(); loads it into an array [R,G,B,A]
```

#### 3. Dividing screen, Getting brightness of each line
```
linesColor[i] = [
  capture.pixels[_index * 4 + 0], // R
  capture.pixels[_index * 4 + 1], // G
  capture.pixels[_index * 4 + 2], // B
  255
];

let _colorValueSum = 
  (linesColor[i][0] + linesColor[i][1] + linesColor[i][2]) / 3.0;
```
Converts RGB into a Brightness value

#### 4. Motion detection
```
let _diffColorValue = abs(_colorValueSum - linesOldSum[i]);

if (_diffColorValue > 40) {
    linesTrigger[i] = true;
    linesOldSum[i] = _colorValueSum;
}
```
if (currentbrightness - oldbrightness) > 40: movement detected

#### 5. Triggering movement (visual feedback)
```
if (linesTrigger[i] === true) {
    linesMovSpeed[i] = 10.0;
}
linesXPos[i] = linesXPos[i] + linesMovSpeed[i];
ellipse(linesXPos[i], y_position, 10, 10);
```
dot travels across screen

#### 6. Playing sound
```
polySynth.triggerAttackRelease(
    noteListWhole[19 - i], 
    "32t", 
    now
);
```
Duration of note is assigned (32nd-note triplet in music notation), plays imediately

- Thus, the screen is divided into 20 horizontal lines, and for each line, the program checks the brightness of pixels from the camera feed. if there is a sudden change in brightness(which means movement), that line is "triggered". when triggered, a small dot is sent from that point across the screen along the line. once the dot reaches the centre of the screen, the prog uses Tone.js to play the music note assigned to that line. each line corresponds to a note of different pitch, making unique sounds.

## 4. Contributing.md
There is no contributing.md file yet, but contributors can fork the repo, make changes, and then submit a pull request.

## 5. Interesting fact
Different horizontal lines on the screen represent notes of different pitches, you can play sa re ga ma or even small tunes of sonds in a very specific way. i really enjoyed messing around with this site and am inspired to build something interactive like this in the future. In todays world filled with identical looking ai-generated websites with the same landing page and no orignality, i found 'chrome experiments' (the place where i found this project), very refreshing to scroll through.
