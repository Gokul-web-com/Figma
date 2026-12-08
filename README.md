# Ex09 Event Registration Web Application
## Date:8/12/2026
## REG NO:26004714

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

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
<div class="login" ><img class="LOGO" src="img/LOGO-1.png" />
<img class="img" src="img/LOGO-2.png" />
<img class="rectangle" src="img/rectangle-1.svg" />
<div class="REGSITER" ><div class="property-default" ><div class="text-wrapper" >REGSITER</div></div></div></div>
</body>
</html>
```
```
.login {
  background-color: #f8f009;
  overflow: hidden;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.login .LOGO {
  top: -86px;
  left: -448px;
  width: 151px;
  height: 30px;
  position: absolute;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.login .img {
  top: 103px;
  left: 50px;
  width: 317px;
  height: 64px;
  position: absolute;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.login .rectangle {
  position: absolute;
  top: 379px;
  left: 50px;
  width: 304px;
  height: 87px;
}

.login .REGSITER {
  top: 393px;
  left: 105px;
  width: 194px;
  height: 59px;
  border-radius: 5px;
  overflow: hidden;
  border: 1px dashed;
  border-color: #6c1ad5;
  position: absolute;
  display: flex;
}

.login .property-default {
  margin-top: 15px;
  width: 174px;
  height: 44px;
  margin-left: 10px;
  position: relative;
}

.login .text-wrapper {
  width: 100%;
  height: 100%;
  top: -6.82%;
  left: 0;
  align-items: center;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #1decec;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
  position: absolute;
  display: flex;
}

```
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
<div class="home" ><div class="frame" ></div>
<div class="rectangle" ></div>
<div class="text-wrapper" >DRESTEIN</div>
<img class="img" src="img/rectangle-4.svg" />
<div class="div" >Events</div>
<div class="rectangle-2" ></div>
<div class="celanza" > Celanza</div>
<div class="div-wrapper" ><div class="text-wrapper-2" >Arora Night</div></div>
<div class="text" ></div>
<div class="text-wrapper-3" >Events</div></div>
</body>
</html>
```
```
.home {
  background-color: #ff00f6;
  overflow: hidden;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.home .frame {
  position: absolute;
  top: 207px;
  left: 67px;
  width: 266px;
  height: 79px;
  background-color: #e0ea1b;
}

.home .rectangle {
  top: 584px;
  height: 67px;
  background-color: #f2098d;
  position: absolute;
  left: 67px;
  width: 266px;
}

.home .text-wrapper {
  position: absolute;
  top: 594px;
  left: 105px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.home .img {
  top: 760px;
  height: 66px;
  position: absolute;
  left: 67px;
  width: 266px;
}

.home .div {
  top: 836px;
  left: 406px;
  color: #000000;
  position: absolute;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.home .rectangle-2 {
  top: 376px;
  height: 65px;
  background-color: #ff0000;
  position: absolute;
  left: 67px;
  width: 266px;
}

.home .celanza {
  position: absolute;
  top: 380px;
  left: 105px;
  width: 269px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.home .div-wrapper {
  position: absolute;
  top: 200px;
  left: -21px;
  width: 475px;
  height: 105px;
  display: flex;
  overflow: hidden;
}

.home .text-wrapper-2 {
  margin-top: 26px;
  width: 436px;
  height: 53px;
  margin-left: 115px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.home .text {
  position: absolute;
  top: 776px;
  left: 65px;
  width: 268px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.home .text-wrapper-3 {
  top: 767px;
  left: 124px;
  color: #ffffff;
  position: absolute;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

```


## OUTPUT:
![alt text](<Screenshot (14).png>)

![alt text](<Screenshot (15).png>)
## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
