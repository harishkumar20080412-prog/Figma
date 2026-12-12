# Ex08 Event Registration Web Application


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
## index.html
~~~
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="macbook-pro" ><img class="background" src="img/background-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >EVENT REGISTRATION</div>
<p class="div" >Register for TECT FEST 2026</p>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >Phone Number</div>
<div class="text-wrapper-3" >REGISTER NOW</div>
<div class="text-wrapper-4" >Full Name</div>
<img class="img" src="img/rectangle-3.svg" />
<div class="enter-your-full-name" >Enter&nbsp;&nbsp;your&nbsp;&nbsp;full&nbsp;&nbsp;name</div>
<div class="text-wrapper-5" >Email Address</div>
<img class="rectangle-3" src="img/rectangle-4.svg" />
<div class="text-wrapper-6" >Enter your email address</div>
<img class="rectangle-4" src="img/rectangle-5.svg" />
<div class="text-wrapper-7" >Enter your phone Number</div>
<div class="rectangle-5" ></div>
<div class="text-wrapper-8" >College/Department</div>
<img class="rectangle-6" src="img/rectangle-7.svg" />
<div class="text-wrapper-9" >College Name/Department</div>
<div class="text-wrapper-10" >Select Event</div>
<div class="rectangle-7" ></div>
<div class="text-wrapper-11" >Enter Event Name</div>
<div class="text" ></div>
<div class="text-wrapper-12" >SUBMIT</div></div>
</body>
</html>
~~~
## Global.css
~~~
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Medium";
  src: local("Inter-Medium");
}
~~~
## Style.css
~~~
.macbook-pro {
  background-color: #ffffff;
  width: 100%;
  min-width: 1512px;
  min-height: 1003px;
  position: relative;
}

.macbook-pro .background {
  position: absolute;
  top: 0;
  left: 0;
  width: 1512px;
  height: 1003px;
  aspect-ratio: 1.75;
}

.macbook-pro .rectangle {
  position: absolute;
  top: 6px;
  left: 344px;
  width: 677px;
  height: 148px;
  background-color: #d9d9d9;
}

.macbook-pro .text-wrapper {
  position: absolute;
  top: 34px;
  left: 418px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #17365d;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.macbook-pro .div {
  position: absolute;
  top: 201px;
  left: 483px;
  width: 579px;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #330000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.macbook-pro .rectangle-2 {
  position: absolute;
  top: 268px;
  left: 182px;
  width: 1116px;
  height: 553px;
  background-color: #e8e7e7;
  border-radius: 7px;
}

.macbook-pro .text-wrapper-2 {
  position: absolute;
  top: 648px;
  left: 229px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.macbook-pro .text-wrapper-3 {
  position: absolute;
  top: 290px;
  left: 515px;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.macbook-pro .text-wrapper-4 {
  position: absolute;
  top: 403px;
  left: 220px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.macbook-pro .img {
  position: absolute;
  top: 464px;
  left: 229px;
  width: 344px;
  height: 38px;
}

.macbook-pro .enter-your-full-name {
  position: absolute;
  top: 472px;
  left: 246px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #737272;
  font-size: 16px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.macbook-pro .text-wrapper-5 {
  position: absolute;
  top: 530px;
  left: 226px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.macbook-pro .rectangle-3 {
  position: absolute;
  top: 589px;
  left: 232px;
  width: 341px;
  height: 37px;
}

.macbook-pro .text-wrapper-6 {
  position: absolute;
  top: 597px;
  left: 248px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #5c5b5b;
  font-size: 16px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.macbook-pro .rectangle-4 {
  position: absolute;
  top: 696px;
  left: 229px;
  width: 344px;
  height: 31px;
}

.macbook-pro .text-wrapper-7 {
  position: absolute;
  top: 702px;
  left: 246px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #757272;
  font-size: 16px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.macbook-pro .rectangle-5 {
  position: absolute;
  top: 746px;
  left: 1040px;
  width: 226px;
  height: 58px;
  background-color: #686dff;
  border: 1px solid;
  border-color: #000000;
}

.macbook-pro .text-wrapper-8 {
  position: absolute;
  top: 403px;
  left: 690px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.macbook-pro .rectangle-6 {
  position: absolute;
  top: 468px;
  left: 722px;
  width: 532px;
  height: 34px;
}

.macbook-pro .text-wrapper-9 {
  position: absolute;
  top: 472px;
  left: 739px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #817e7e;
  font-size: 16px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.macbook-pro .text-wrapper-10 {
  position: absolute;
  top: 544px;
  left: 690px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.macbook-pro .rectangle-7 {
  position: absolute;
  top: 600px;
  left: 722px;
  width: 532px;
  height: 48px;
  background-color: #ffffff;
  border: 1px solid;
  border-color: #060505;
}

.macbook-pro .text-wrapper-11 {
  position: absolute;
  top: 618px;
  left: 741px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #969292;
  font-size: 16px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.macbook-pro .text {
  position: absolute;
  top: 763px;
  left: 1053px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.macbook-pro .text-wrapper-12 {
  position: absolute;
  top: 753px;
  left: 1074px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}
~~~
## Index.html
~~~
   <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="macbook-pro" ><img class="background" src="img/background-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >EVENT REGISTRATION</div>
<p class="div" >Register for TECT FEST 2026</p>
<div class="rectangle-2" ></div>
<div class="REGISTRATION-WAS" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REGISTRATION&nbsp;&nbsp;WAS&nbsp;&nbsp;SUCCESSFUL</div>
<p class="ADMISSION-FORM-WILL" >&nbsp;&nbsp;ADMISSION FORM WILL BE REPORTED <br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; SOON</p>
<div class="ALL-THE-BEST-FOR" >ALL&nbsp;&nbsp;THE&nbsp;&nbsp;BEST&nbsp;&nbsp;FOR&nbsp;&nbsp;EVENT</div></div>
</body>
</html>
~~~

## Global.css
~~~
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Medium";
  src: local("Inter-Medium");
}
~~~

## style.css
~~~
.macbook-pro {
  background-color: #ffffff;
  width: 100%;
  min-width: 1512px;
  min-height: 1003px;
  position: relative;
}

.macbook-pro .background {
  position: absolute;
  top: 0;
  left: 0;
  width: 1512px;
  height: 1003px;
  aspect-ratio: 1.75;
}

.macbook-pro .rectangle {
  position: absolute;
  top: 6px;
  left: 344px;
  width: 677px;
  height: 148px;
  background-color: #d9d9d9;
}

.macbook-pro .text-wrapper {
  position: absolute;
  top: 34px;
  left: 418px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #17365d;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.macbook-pro .div {
  position: absolute;
  top: 201px;
  left: 483px;
  width: 579px;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #330000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.macbook-pro .rectangle-2 {
  position: absolute;
  top: 268px;
  left: 182px;
  width: 1116px;
  height: 553px;
  background-color: #e8e7e7;
  border-radius: 7px;
}

.macbook-pro .REGISTRATION-WAS {
  position: absolute;
  top: 339px;
  left: 370px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.macbook-pro .ADMISSION-FORM-WILL {
  position: absolute;
  top: 423px;
  left: 441px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.macbook-pro .ALL-THE-BEST-FOR {
  position: absolute;
  top: 567px;
  left: 510px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}
~~~
## OUTPUT:
<img width="880" height="652" alt="image" src="https://github.com/user-attachments/assets/c4b5033d-2cd6-42ad-a0f3-b3053e98174e" />

<img width="913" height="693" alt="image" src="https://github.com/user-attachments/assets/4dfa65cb-991c-4269-9904-8bbdab15aa76" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
