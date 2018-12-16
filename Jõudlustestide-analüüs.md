Jõudlustestid viisin läbi keskkonnas [https://loadimpact.com](https://loadimpact.com). Vastav test simuleerib 50 samaaegset kasutajat asukohas London (50%) ja Ashburn (50%). Algul kasutajate arvu suurendatakse, seejärel hoitakse stabiilselt 50 peal ja lõpuks langetatakse 1 kasutajani tagasi. 
Jooniselt on näha, et virtuaalkasutajate kasvades ja langedes response time säilitas stabiilsuse ja oli väikeste kõikumistega 73ms ringis. Järelikult ei muutunud veebilehe laadimine kasutajate suurenedes ega vähenedes aeglasemaks.

![image1](https://user-images.githubusercontent.com/42935790/50054422-54988480-014a-11e9-9d34-36ae255ab9f1.png)

CPU püsib stabiilselt 42% kandis ning mälukasutus on konstantselt 4%.

![image2](https://user-images.githubusercontent.com/42935790/50054508-4008bc00-014b-11e9-965c-bb13867441af.png)

Nii CPU kui ka laadimisaja graafiku alguses on väga suur hüpe, mis võib olla tingitud andmebaasi ühendusest. 

CPU testimise ajal:
![image3](https://user-images.githubusercontent.com/42935790/50054581-169c6000-014c-11e9-8b74-70df821c9d3b.png)
CPU pärast testimist:
![image4](https://user-images.githubusercontent.com/42935790/50054583-1b611400-014c-11e9-9b45-f7781b5a83b8.png)

Mälukasutus testimise ajal:
![image5](https://user-images.githubusercontent.com/42935790/50054651-e903e680-014c-11e9-8a48-d32d1dc1c6d8.png)
Mälukasutus pärast testimist:
![image6](https://user-images.githubusercontent.com/42935790/50054653-ea351380-014c-11e9-91e9-5cf2a285ebcc.png)