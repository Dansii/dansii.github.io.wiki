# RESERVATION-SYSTEM-DS

Original repository - https://gitlab.fel.cvut.cz/simonda6/reservation-system-ds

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

## Prihlasovaci udaje admina

username : admin@mail.com
password : Password123

## Popis

Webova aplikace predstavuje prosty system pro rezervaci tanecnich lekci. 
Admin muze pridavat nebo mazat lekce 
Uzivatel muze prihlasit se na lekce a odhlasit se.

## Pouzite technologie

react js,
styled components,
localStorage,
react-hook-form,
historyApi,
effector(state manager for react)


## Manual

Projekt obsahuje nekolik stranek

1. https://dansii.github.io/#/sign-in - stranka prihlasovani
2. https://dansii.github.io/#/sign-up - stranka rezervace
3. https://dansii.github.io/#/dashboard - hlavni stranka se vsemi lekcemi
    
<img width="201" alt="image" src="https://user-images.githubusercontent.com/59777521/171061524-1beba77d-ff0e-49ef-bd61-b28e0ccb2918.png">
Pomoci tlacitka "Create lesson" (zobrazuje se jenom pro admina) muzete pridat lekce 
<img width="306" alt="image" src="https://user-images.githubusercontent.com/59777521/171061596-1d54e485-3bca-4ae0-b5eb-da3de676e33a.png">


Po pridani v tabulce se objevi lekce, na strance je paginace
<img width="208" alt="image" src="https://user-images.githubusercontent.com/59777521/171061661-6aab8e5b-aafd-474a-869b-c5953fc30216.png">

Admin lekce muze smazat pomoci tlacitka 
<img width="54" alt="image" src="https://user-images.githubusercontent.com/59777521/171061705-15ae38bf-8c14-48a2-9c33-468ac3e2e313.png">

Uzivatel se na lekce muze prihlasit nebo odhasit pomoci tlacitka "+" nebo "-"
<img width="43" alt="image" src="https://user-images.githubusercontent.com/59777521/171061787-31a1429c-949e-4bc1-b163-03f890896f2d.png">
<img width="46" alt="image" src="https://user-images.githubusercontent.com/59777521/171061885-bb680bba-9dd1-4a5b-a8b7-25151ecd5322.png">

Pak uzivatel muze prejit na stranku s rezerovanymi lekcemi pomoci tlacitka "Reservations"
<img width="121" alt="image" src="https://user-images.githubusercontent.com/59777521/171061978-80346cdd-b7db-4d60-9f78-5b6b635f4a22.png">
<img width="1269" alt="image" src="https://user-images.githubusercontent.com/59777521/171062221-17c3e6c8-cf84-483a-8e3a-436a0f8bd573.png">




