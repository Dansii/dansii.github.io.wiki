# KAJ-TIME

Original repository - https://gitlab.fel.cvut.cz/grishmir/kaj0time

Code was transfered due to the problems with GitLab Pages.

| Requirement  | Complete | Where or how |
| ------------- | ------------- |------------- |
| HTML 5 |
| Validita  (validator)| :heavy_check_mark:|
| Validita  prohlížeče | :heavy_check_mark:| 
| Semantické značky  | :heavy_check_mark:| pouzival UI kit
| Grafika - SVG / Canvas | :heavy_check_mark:| sign-in/up pages
| Média - Audio/Video  | :heavy_check_mark:| on sign-in/up pages
| Formulářové prvky  | :heavy_check_mark:| on sign-in/up and create lesson form
| Offline aplikace  | :x:| nevyplyva z zadani
| CSS |
| Pokročilé selektory  | :heavy_check_mark:| sign-in/up component
| Vendor prefixy  | :heavy_check_mark:| -webkit-font-smoothing -moz-osx-font-smoothing
| CSS3 transformace 2D/3D  | :heavy_check_mark:| sign-in/up button
| CSS3 transitions/animations  | :heavy_check_mark:| sign-in/up button
| Media queries  | :x:| +/-, nepsal jsem jich ale nejak to na mobilu vypada neuplne dobre
| Javascript  |
| OOP přístup  | :heavy_check_mark:| 
| Použití JS frameworku či knihovny  | :heavy_check_mark: | react app
| Použití pokročilých JS API | :heavy_check_mark:| localStorage
| Funkční historie |:heavy_check_mark:| historyApi, HistoryGate (app.js)
| Ovládání medií | :x:| 
| Offline aplikace |:x:| nevyplyva z zadani
| JS práce se SVG  |:x:| nevyplyva z zadani


## Description

The project involves a simple timer that allows you to keep track of the work done. It is possible to enable several timers at the same time, as well as to select a project for a specific timer.

It was decided not to use frameworks for a better understanding of JavaScript.

Application works without any backend, so it does not require an internet connection for using.

## Manual

First, create a project by clicking on the 'projects' button and then clicking on the plus icon. A standard project will automatically be created and can be changed by clicking on the change icon. After entering press ENTER to save the changes.
![image](https://user-images.githubusercontent.com/94994950/170844462-c5833a03-521a-430c-8e16-667015573e56.png)


Then click on the Start timer button, in the window that appears, select a name for your timer and project. After confirmation, a timer will be created. 

![image](https://user-images.githubusercontent.com/94994950/170844478-fac89c1d-8142-48cd-8a0d-769c2cf83bcc.png)

Timer can be stopped by clicking on the pause icon in the active timers section.

![image](https://user-images.githubusercontent.com/94994950/170844512-487f722e-a164-4336-b652-867da3988727.png)

