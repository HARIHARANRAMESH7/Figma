# Ex08 Event Registration Web Application
## Date:18.12.2026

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
<div class="new-year-festival" ><div class="countdown-artwork" ><img class="clock-dial-fireworks" src="img/clock-dial-fireworks-and-sparks.svg" />
<div class="midnight-dial" ><div class="text-wrapper" >00:00</div>
<div class="div" >MIDNIGHT</div></div></div>
<div class="text-wrapper-2" >New Year<br/>Festival</div></div>
</body>
</html>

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
/* @FONTWARNING[{"type": "restricted", "family": "IBM Plex Mono-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "IBM Plex Mono-Medium";
  src: local("IBM Plex Mono-Medium");
}
/* @FONTWARNING[{"type": "restricted", "family": "Playfair Display-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Playfair Display-Bold";
  src: local("Playfair Display-Bold");
}


.new-year-festival {
  display: flex;
  flex-direction: column;
  height: 772px;
  align-items: flex-start;
  position: relative;
  overflow: hidden;
  background: linear-gradient(
    0deg,
    rgba(19, 11, 28, 1) 0%,
    rgba(41, 24, 47, 1) 56%,
    rgba(19, 11, 28, 1) 100%
  );
}

.new-year-festival .countdown-artwork {
  position: absolute;
  top: 338px;
  left: 14px;
  width: 430px;
  height: 300px;
}

.new-year-festival .clock-dial-fireworks {
  position: absolute;
  top: 0;
  left: 0;
  width: 416px;
  height: 300px;
}

.new-year-festival .midnight-dial {
  position: absolute;
  top: 161px;
  left: 152px;
  width: 125px;
  height: 60px;
  display: flex;
  flex-direction: column;
  gap: 3px;
}

.new-year-festival .text-wrapper {
  margin-left: 20.5px;
  width: 84px;
  height: 34px;
  font-family: "IBM Plex Mono-Medium", Helvetica;
  font-weight: 500;
  color: #ffebd0;
  font-size: 28px;
  letter-spacing: 0;
  line-height: 34px;
  white-space: nowrap;
}

.new-year-festival .div {
  margin-left: 37.5px;
  width: 50px;
  height: 12px;
  font-family: "IBM Plex Mono-Medium", Helvetica;
  font-weight: 500;
  color: #f8ca83;
  font-size: 8px;
  letter-spacing: 1.65px;
  line-height: 12px;
  white-space: nowrap;
}

.new-year-festival .text-wrapper-2 {
  position: relative;
  align-self: stretch;
  height: 124px;
  margin-top: -1px;
  font-family: "Playfair Display-Bold", Helvetica;
  font-weight: 700;
  color: #fff4e6;
  font-size: 66px;
  text-align: center;
  letter-spacing: -2.35px;
  line-height: 61px;
}

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="new-year-festival" ><div class="registration" ><div class="div" ><div class="text-wrapper" >NEW YEAR FESTIVAL</div>
<div class="text-wrapper-2" >2027</div></div>
<div class="divider" ></div>
<div class="text-wrapper-3" >Event registration</div>
<p class="p" >Fill in your details to join the celebration.</p></div>
<div class="registration-form" ><div class="div" ><div class="text-wrapper-4" >Your details</div>
<div class="text-wrapper-5" >01 / 01</div></div>
<div class="div-2" ><input class="name" placeholder="Name" type="text" />
<input class="input" placeholder="Enter your full name" type="text" /></div>
<div class="gender-and-age" ><div class="div-3" ><div class="text-wrapper-6" >Gender</div>
<div class="input-2" ><div class="placeholder" >Select gender</div>
<div class="dropdown-indicator" >⌄</div></div></div>
<div class="div-3" ><div class="text-wrapper-6" >Age</div>
<input class="input" placeholder="Enter age" type="number" /></div></div>
<div class="div-2" ><div class="text-wrapper-6" >Register Number</div>
<div class="placeholder-wrapper" ><p class="placeholder" >Enter your college register number</p></div></div>
<div class="div-2" ><div class="text-wrapper-6" >Department</div>
<div class="input-2" ><div class="placeholder" >Select your department</div>
<div class="dropdown-indicator" >⌄</div></div></div>
<div class="div-2" ><label class="text-wrapper-6" for="input-1">Email ID</label>
<input class="input" placeholder="you@example.com" type="email" id="input-1" /></div>
<div class="submit-registration" ><div class="text-wrapper-7" >Submit registration</div></div></div></div>
</body>
</html>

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
/* @FONTWARNING[{"type": "restricted", "family": "IBM Plex Mono-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "IBM Plex Mono-Medium";
  src: local("IBM Plex Mono-Medium");
}
/* @FONTWARNING[{"type": "restricted", "family": "Playfair Display-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Playfair Display-Bold";
  src: local("Playfair Display-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-SemiBold";
  src: local("Inter-SemiBold");
}
.new-year-festival {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  position: relative;
  background-color: #fbf2e6;
}

.new-year-festival .registration {
  padding: 24px 26px;
  flex: 0 0 auto;
  background: linear-gradient(
    58deg,
    rgba(19, 11, 28, 1) 0%,
    rgba(56, 32, 56, 1) 100%
  );
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 12px;
  position: relative;
  align-self: stretch;
  width: 100%;
}

.new-year-festival .div {
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.new-year-festival .text-wrapper {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "IBM Plex Mono-Medium", Helvetica;
  font-weight: 500;
  color: #f8ca83;
  font-size: 11px;
  letter-spacing: 2px;
  line-height: 16px;
  white-space: nowrap;
}

.new-year-festival .text-wrapper-2 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "IBM Plex Mono-Medium", Helvetica;
  font-weight: 500;
  color: #f8ca83;
  font-size: 11px;
  letter-spacing: 1.7px;
  line-height: 16px;
  white-space: nowrap;
}

.new-year-festival .divider {
  position: relative;
  align-self: stretch;
  width: 100%;
  height: 1px;
  background-color: #685167;
}

.new-year-festival .text-wrapper-3 {
  position: relative;
  align-self: stretch;
  font-family: "Playfair Display-Bold", Helvetica;
  font-weight: 700;
  color: #fff4e6;
  font-size: 38px;
  letter-spacing: -0.6px;
  line-height: 47px;
}

.new-year-festival .p {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #d8bbc4;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 20px;
}

.new-year-festival .registration-form {
  height: 617px;
  padding: 22px 26px;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 12px;
  position: relative;
  align-self: stretch;
  width: 100%;
}

.new-year-festival .text-wrapper-4 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #190f23;
  font-size: 16px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

.new-year-festival .text-wrapper-5 {
  position: relative;
  width: fit-content;
  font-family: "IBM Plex Mono-Medium", Helvetica;
  font-weight: 500;
  color: #6d5965;
  font-size: 10px;
  letter-spacing: 1px;
  line-height: 16px;
  white-space: nowrap;
}

.new-year-festival .div-2 {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.new-year-festival .name {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #190f23;
  font-size: 12px;
  letter-spacing: 0;
  line-height: 16px;
  white-space: nowrap;
  background: transparent;
  border: none;
  padding: 0;
}

.new-year-festival .input {
  height: 49px;
  padding: 0px 12px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #fffaf3;
  border-radius: 6px;
  overflow: hidden;
  border: 1px solid;
  border-color: #cdbdb8;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #6d5965;
  font-size: 13px;
  letter-spacing: 0;
  line-height: 17px;
  white-space: nowrap;
}

.new-year-festival .gender-and-age {
  display: flex;
  align-items: center;
  gap: 12px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.new-year-festival .div-3 {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  position: relative;
  flex: 1;
  flex-grow: 1;
}

.new-year-festival .text-wrapper-6 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #190f23;
  font-size: 12px;
  letter-spacing: 0;
  line-height: 16px;
  white-space: nowrap;
}

.new-year-festival .input-2 {
  display: flex;
  height: 49px;
  align-items: center;
  justify-content: space-between;
  padding: 0px 12px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #fffaf3;
  border-radius: 6px;
  overflow: hidden;
  border: 1px solid;
  border-color: #cdbdb8;
}

.new-year-festival .placeholder {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #6d5965;
  font-size: 13px;
  letter-spacing: 0;
  line-height: 17px;
  white-space: nowrap;
}

.new-year-festival .dropdown-indicator {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #4e3c47;
  font-size: 16px;
  letter-spacing: 0;
  line-height: 17px;
  white-space: nowrap;
}

.new-year-festival .placeholder-wrapper {
  display: flex;
  height: 49px;
  align-items: center;
  padding: 0px 12px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #fffaf3;
  border-radius: 6px;
  overflow: hidden;
  border: 1px solid;
  border-color: #cdbdb8;
}

.new-year-festival .submit-registration {
  display: flex;
  height: 48px;
  align-items: center;
  justify-content: center;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #382038;
  border-radius: 8px;
  overflow: hidden;
}

.new-year-festival .text-wrapper-7 {
  position: relative;
  width: fit-content;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #fff4e6;
  font-size: 15px;
  letter-spacing: 0;
  line-height: 20px;
  white-space: nowrap;
}
New Year
Festival
NEW YEAR FESTIVAL
2027
NEW YEAR FESTIVAL
2027
Event registration
Event details
Fill in your details to join the celebration.
31 Dec 2026  ·  New Year’s Eve
Your details
01 / 01
Name
Festival lineup
SUGGESTED PROGRAM
Enter your full name
01
Live music & dance
Gender
Age
Cheer on student performers.
Select gender
⌄
Enter age
Team games
02
Join quick, friendly group challenges.
Register Number
Enter your college register number
03
New Year wish wall
Leave a wish or resolution for 2027.
Department
04
Midnight countdown
Select your department
⌄
Count down to 2027 together.
00:00
Email ID
MIDNIGHT
you@example.com
Submit registration
26007554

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

.box {
    width: 215px;
    height: 74px;
}

.box .rectangle {
    position: fixed;
    top: 252px;
    left: 522px;
    width: 215px;
    height: 74px;
    background-color: #d9d9d9;
}

```
## OUTPUT:
<img width="216" height="412" alt="Screenshot 2026-12-19 224436" src="https://github.com/user-attachments/assets/e36e6cf9-c252-4505-b4c3-c2b54c654f31" />
<img width="802" height="691" alt="Screenshot 2026-12-19 222213" src="https://github.com/user-attachments/assets/c9820352-0a57-4208-a2e2-e4951eb5aa02" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
