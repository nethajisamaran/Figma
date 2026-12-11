# Ex08 Event Registration Web Application
## Date:11/12/26

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
html
```
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><img class="image" src="img/image-1.png" />
<img class="image" src="img/image-3.png" />
<img class="img" src="img/image-2.png" />
<div class="annual-party-where" >annual party<br/>where celebration</div>
<div class="rectangle" ></div>
<div class="text-wrapper" >login</div>
<div class="div" ></div>
<div class="text-wrapper-2" >register</div></div>
</body>
</html>
```
global.css
```
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
```
style.css
```
.iphone-pro {
  background-color: #ffffff;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.iphone-pro .image {
  position: absolute;
  top: 0;
  left: 181px;
  width: 221px;
  height: 234px;
  aspect-ratio: 1;
  object-fit: cover;
}

.iphone-pro .img {
  position: absolute;
  top: 33px;
  left: 1px;
  width: 275px;
  height: 78px;
  aspect-ratio: 3.52;
  object-fit: cover;
}

.iphone-pro .annual-party-where {
  position: absolute;
  top: 166px;
  left: 25px;
  width: 349px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #1125a9;
  font-size: 36px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .rectangle {
  top: 728px;
  height: 146px;
  background-color: #b33739;
  box-shadow: inset 0px 4px 4px #00000040;
  position: absolute;
  left: 0;
  width: 402px;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 762px;
  left: 107px;
  width: 145px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #2a155c;
  font-size: 64px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .div {
  top: 481px;
  height: 167px;
  background-color: #9789fd;
  position: absolute;
  left: 0;
  width: 402px;
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 526px;
  left: 63px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 64px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}
```


## OUTPUT:
<img width="402" height="793" alt="Screenshot 2026-12-11 172935" src="https://github.com/user-attachments/assets/828cd48b-d038-4af9-95c2-6cb40a38de47" />

<img width="392" height="783" alt="Screenshot 2026-12-11 172949" src="https://github.com/user-attachments/assets/db82c5c9-6ca4-4dc3-8498-7bc0187ab784" />

<img width="461" height="772" alt="Screenshot 2026-12-11 173003" src="https://github.com/user-attachments/assets/e627392f-895d-4e8a-a139-bc8d41f82403" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
