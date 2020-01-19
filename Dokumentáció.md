## Feladat: 
Egy olyan alkalmazás létrehozása amely fixált távolságból készült képek esetén pénzérmékről (HUF) készült fényképeken felismeri az érméket és megállapítja az érmék összértékét.

A Széchenyi István Egyetem Mérnökinformatikus szakának Gépi látás (GKLB_INTM038) elnevezésű kurzusra került elkészítésre jelen projekt.

## A megvalósítás elméleti háttere: 

A projekt az alapvető feladatát az érmék felismerését éldetektálással hajtja végre. Él ott található, ahol az intenzitás érték nagy mértékben hirtelen megváltozik. A képen éleket lehet az első- vagy másodrendű deriváltak számításával keresni. Mindkettő nagyon zajérzékeny, ezért célszerű előzőleg képsimítást végezni a zaj hatásának csökkentésére, amely a feladatban Gauss szűrő alkalmazásával kerül megvalósításra. 

## Az algoritmus működése:

A feladat Python nyelven került megvalósításra, az OpenCV Numpy és Matplotlib könyvtárak felhasználásával.

<a href="https://ibb.co/vmNgXX0"><img src="https://i.ibb.co/5vQtKKb/Untitled-Diagram-1.jpg" alt="Untitled-Diagram-1" border="0"></a>

A feldolgozandó képfájl megnyitását követően átméretezésre került az egységes méretarányokra tekintettel. Az átméretezés az OpenCV resize függvényével kerül végrehajtásra:

```python
filename = "11.jpg"
img = cv2.imread(os.path.join("proba_kepek", filename))

d = 1024 / img.shape[1]
dim = (1024, int(img.shape[0] * d))
resized = cv2.resize(img, dim, interpolation=cv2.INTER_AREA)
```

Az átméretezést követően a tekintettel arra hogy az éldetektálás során nincs szükségünk a színekre, így a színes kép átkonvertálásra kerül szürkeárnyalatossá az cvtColor függvénnyel:

```python
img_gray = cv2.cvtColor(resized, cv2.COLOR_BGR2GRAY)
```

Majd Gauss szűrő alkalmazása következik a zajok eltávolítása céljából, a GaussianBlur függvénnyel:

```python
blur_img = cv2.GaussianBlur(img_gray,(35,35), 0)
```

A szürkeárnyalatos és Gauss szűrővel szűrt képen, éldetektálás segítségével megkeresére kerülnek a kör alakzatok. Ez az OpenCV HoughCircles függvényével kerül végrehajtásra:

A megtalált kör alakzatok jellemzői - középpontjának koordinátái és sugara - egy tömbben kerülnek eltárolásra. 

```python
circles = cv2.HoughCircles(blur_img,cv2.HOUGH_GRADIENT,1,120,param1=40,param2=35, minRadius=50, maxRadius=160)
```
A következő lépésben a megtalált kör alakzatok körül vágásra kerülnek az eredetiképből és külön kerülnek tovább vizsgálásra. 

Ezen belül először HSV színskálára kerülnek konvertálásra, annak érdekében, hogy az intenzitásuk (Value) ellenőrzésre kerüljön. 

Amennyiben a képek intenzitása meghaladja a küszöbéréket, akkor az csökkentésre kerül. Ezzel a túl fényes érmék, szín alapján történő beazonosítását kívánjunk elősegíteni. 

Ezt követően az egyes érméket ábrázolókép részletek átlagos RGB színösszetétele kerül kiszámításra, majd egy tömbben eltárolásra:

```python
circles_color = []
for i in circles[0,:]:
    x=int(i[0])
    y=int(i[1])
    d=int(i[2])
    roi = resized[y - d:y + d, x - d:x + d]
   
    hsv = cv2.cvtColor(roi, cv2.COLOR_BGR2HSV)
    avg_hsv_per_row = np.average(hsv, axis=0)
    avg_hsv = np.average(avg_hsv_per_row, axis=0)

    
    if (avg_hsv[2] > 140):
        hsv[:,:,2] -= 40
        img2 = cv2.cvtColor(hsv, cv2.COLOR_HSV2BGR)
        avg_color_per_row = np.average(img2, axis=0)
        avg_color = np.average(avg_color_per_row, axis=0)
        circles_color.append(avg_color)
        
    else:
        plt.imshow(roi[:,:,::-1])
        plt.show()
        avg_color_per_row = np.average(roi, axis=0)
        avg_color = np.average(avg_color_per_row, axis=0)
        circles_color.append(avg_color)
```

Az eredeti képre a megtalált kör alakok kirajzolása: 

```python
resized_withcircle = resized.copy()

for i in circles[0,:]:
    cv2.circle(resized_withcircle,(i[0],i[1]),i[2],(0,200,0),10)
```

A megtalált érmék értékeinek meghatározása, és az értékek összegének kiszámolása a feltalált körök átmérőjének és szín összetevőjének felhasználásával.

```python
found_coin_values = 0
found_coins = [0,0,0,0,0,0]
coins = [5,10,20,50,100,200]
z = 0 
b = 80
for i in circles[0,:]:
    if (i[2] <= 130 and circles_color[z][0] < b):
        found_coin_values += 5
        found_coins[0] += 1
    elif (i[2] > 130 and i[2] <=140 and circles_color[z][0] < b):
        found_coin_values += 100
        found_coins[4] += 1
    elif (i[2] > 144 and i[2] <=158 and circles_color[z][0] < b):
        found_coin_values += 20
        found_coins[2] += 1
    elif (i[2] > 158 and circles_color[z][0] < b):
        found_coin_values += 200
        found_coins[5] += 1
    elif (i[2] > 135 and i[2] <=150):
        found_coin_values += 10
        found_coins[1] += 1
    elif (i[2] > 150 and i[2] <=160):
        found_coin_values += 50
        found_coins[3] += 1
            
    z = z + 1
```

Eredmény összesítés egy kép vonatkozásában.

```python
print("A ", filename, " fájlban a feltalált érmék darab száma: ", circles.shape[1], 
      "a feltalált érmék kiszámított összértéke pedig", found_coin_values, ".")
print ("A feltalált érmék:")
z = 0
for i in found_coins:
    print( i, " db.", coins[z], "Ft-os")
    z = z + 1
```

## Tesztelés:

A tesztelés kivitelezésére egy tesztelő algoritmus került elkészítésre amely a fenti feladatot elvégzi egy mappában található valamennyi képre és az eredményeket összehasnolítja a helyes eredményeket tartalmazó text fájlal:

```python
class Picture_of_coin:
    count_5 = 0
    count_10 = 0
    count_20 = 0
    count_50 = 0
    count_100 = 0
    count_200 = 0
    found_coins =0
    def __init__(self,count_5,count_10,count_20,count_50,count_100,count_200,found_coins):
        self.count_5 = count_5
        self.count_10 = count_10
        self.count_20 = count_20
        self.count_50 = count_50
        self.count_100 = count_100
        self.count_200 = count_200
        self.found_coins = found_coins

    def sum_value(self):
        return (self.count_5 * 5) + (self.count_10*10) + (self.count_20 * 20) + (self.count_50 * 50) + (self.count_100 * 100) + (self.count_200 *200)

    def set_found_coins(self, n):
        self.found_coins = n

    def print(self):
        print(str(self.count_5) + " db. 5 forintos, " + str(self.count_10) + " db. 10 forintos, " + str(self.count_20) + " db. 20 forintos, " + str(self.count_50) + " db. 50 forintos, " + str(self.count_100) + " db. 100 forintos, " + str(self.count_200) + " db. 200 forintos, összesen " + str(self.found_coins) + " db érme.")


f = open(os.path.join("proba_kepek_2", "eredmenyek.txt"))
x = f.readlines()
f.close()

found_result_array = []
result_array = []

for i in x:
    y =(i.split())
    z = Picture_of_coin(int(y[3]),int(y[4]),int(y[5]),int(y[6]),int(y[7]),int(y[8]),y[1])
    result_array.append(z)

for i in range(1, (len(result_array))):
    filename = str(i) + ".jpg"
    img = cv2.imread(os.path.join("proba_kepek_2", filename))
    d = 1024 / img.shape[1]
    dim = (1024, int(img.shape[0] * d))
    resized = cv2.resize(img, dim, interpolation=cv2.INTER_AREA)
    img_gray = cv2.cvtColor(resized, cv2.COLOR_BGR2GRAY)
    blur_img = cv2.GaussianBlur(img_gray, (35, 35), 0)
    circles = cv2.HoughCircles(blur_img, cv2.HOUGH_GRADIENT, 1, 120, param1=40, param2=35, minRadius=50, maxRadius=160)

    circles_color = []
    for i in circles[0, :]:
        x = int(i[0])
        y = int(i[1])
        d = int(i[2])
        roi = resized[y - d:y + d, x - d:x + d]

        hsv = cv2.cvtColor(roi, cv2.COLOR_BGR2HSV)
        avg_hsv_per_row = np.average(hsv, axis=0)
        avg_hsv = np.average(avg_hsv_per_row, axis=0)

        if (avg_hsv[2] > 140):
            hsv[:, :, 2] -= 40
            img2 = cv2.cvtColor(hsv, cv2.COLOR_HSV2BGR)
            avg_color_per_row = np.average(img2, axis=0)
            avg_color = np.average(avg_color_per_row, axis=0)
            circles_color.append(avg_color)

        else:
            avg_color_per_row = np.average(roi, axis=0)
            avg_color = np.average(avg_color_per_row, axis=0)
            circles_color.append(avg_color)


    z = 0

    actual_pic = Picture_of_coin(0, 0, 0, 0, 0, 0,0)
    b = 85
    for i in circles[0, :]:
        if (i[2] <= 130 and circles_color[z][0] < b):
            actual_pic.count_5 += 1
        elif (i[2] > 130 and i[2] <= 140 and circles_color[z][0] < b):
            actual_pic.count_100 +=1
        elif (i[2] > 144 and i[2] <= 158 and circles_color[z][0] < b):
            actual_pic.count_20 += 1
        elif (i[2] > 158 and circles_color[z][0] < b):
            actual_pic.count_200 +=1
        elif (i[2] > 135 and i[2] <= 150):
            actual_pic.count_10 +=1
        elif (i[2] > 150 and i[2] <= 160):
            actual_pic.count_50 += 1

        z = z + 1
    actual_pic.set_found_coins(circles.shape[1])
    found_result_array.append(actual_pic)

correct_coin_numbers = 0
correct_coin_values = 0

for i in range(0, (len(result_array) - 1)):


    if (int(result_array[i].found_coins) == int(found_result_array[i].found_coins)):
        correct_coin_numbers += 1
    if (int(result_array[i].sum_value()) == int(found_result_array[i].sum_value())):
        correct_coin_values += 1

print(" Az érmek darab számát", (len(result_array)) ,"kép feldolgozása során, az algoritmus ", int(correct_coin_numbers/(len(result_array)-1) * 100), "% ban találta el, míg az érmék összértékét ", int(correct_coin_values/(len(result_array)-2) * 100), "% ban. \n" )
print("A hibák részletezése: \n")
for i in range(0, (len(result_array) - 1)):
    if (int(result_array[i].found_coins) != int(found_result_array[i].found_coins)) or (int(result_array[i].sum_value()) != int(found_result_array[i].sum_value())) :
        print(str(i+1) + ". képen hibásan ismerte fel az érméket az algoritmus. \n")
        print("A képen látgató érmék száma:")
        result_array[i].print()
        print("Az algoritmus által megtalált érmék száma:")
        found_result_array[i].print()
        print("\n")
```

### Első teszt:

A tesztelést először természetes fényviszonyok között készített 27 darab képen végeztem el. A  teszt eredményeként megállapításra került, hogy az algoritmus a képek 100 %-án találta el az érmék számát, míg az érmék beazonosítása 80 %-ban történt helyesen.

### Második teszt:

Ezt követően ugyan akkora távolságból mesterséges fényviszonyok között készített 24 képen került tesztelésre az algoritmus. A  teszt eredményeként megállapításra került, hogy az algoritmus a képek 95 %-án találta el az érmék számát, míg az érmék beazonosítása 50 %-ban történt helyesen.

### Harmadik teszt: 

Ebben az esetben mesterséges fény viszonyok között 8 olyan kép került vizsgálatra ahol a pénzérmék egymás fedésében is helyezkedtek el. A  teszt eredményeként megállapításra került, hogy az algoritmus a képek 42 %-án találta el az érmék számát, míg az érmék beazonosítása 16 %-ban történt helyesen.

A tesztek eredményeként megállapítható, hogy az algoritmus működését befolyásolják a fényviszonyok, tekintettel arra, hogy az érmék kategorizálása során azok színösszetételére is figyelemmel kerül sor.

## Felhasználói leírás:

Az érmefelismerő alkalmazás a runnable.py script futtatásával használható, amely első paraméterként a script gyökérkönyvtárában található feldolgozni kívánt kép fájl nevét kéri. *- pl.: python runnable.py 1.jpg -*

A futtatáshoz szükséges a Opencv könyvtár előzetes telepítése. 