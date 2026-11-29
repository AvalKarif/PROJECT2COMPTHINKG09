# PROJECT2COMPTHINKG09
`berkomril.py` - Farris's version, limited building and room number

`main.py`- Nendra's version, unlimited building and room number. Additionally, all booked schedule can be seen in the calendar feature.

# `main.py` code explanation
Skip to **Building Array Functionality Explanation** to know how the building array works.
`main.py` is composed of 16 subprogram which will be explained below

## Console clearing function (`cc()`)
```py
def cc(): # Console clearing function
    oss = platform.system()
    if oss=="Windows":
        os.system("cls")
    elif oss=="Darwin" or oss=="Linux":
        os.system("clear")
```
The console clearing function is universal, meaning that it accomodates all OS

## Non-today building's availability (`od(inp, arr)`)
```py
# Date free building availability
def od(inp,arr): 
    arr[7].append(inp)
    arr[8].append(["FREE" for i in range(Bn)])
```
Originally purposed for free building only, the function is run everytime a date (today's date included) doesn't have the per-building availability in the array. Inputs respectively: Date, Main Array

## 2 versions of integer input validator (`icc(num)` and `icm(num)`)
```py
# Validating if an input is integer or not (For non-main functions)
def icc(num): 
    if(num!="q" and num!="c" and num!="n"): # If the input is not meant to quit the program
        try:
            int(num)
        except ValueError:
            return "FAIL" 
        else:
            return "INT"
    elif(num=="n"):
        return "SKIP"
    else:
        return "SIGINT"

# Validating if an input is integer or not (For main function)
def icm(num): 
    if(num!="q" and num!="c"): # If the input is not meant to quit the program
        try:
            int(num)
        except ValueError:
            return "FAIL" 
        else:
            return "INT"
    else:
        return "SIGINT"
```
Both of this function serves the same purpose which is to validate if the input `num` is integer or not. The difference is in the `icm(num)`, there's no option to skip the building.

## Number-to-date and date-to-number converter (`ntd(mode, date)` and `dtn(mode, inp)`)
```py
# Number format to date
def ntd(mode, date): 
    if(mode=="f"):
        return ((date[0]+date[1])+" "+str(mo[int(date[3]+date[4])-1])+" "+("20"+date[6]+date[7]))
    if(mode=="y"):
        return ("20"+date[6]+date[7])
    if(mode=="m"):
        return str(mo[int(date[3]+date[4])-1])
    if(mode=="d"):
        return (date[0]+date[1])

# Date to number format
def dtn(mode, inp): 
    end=""
    if(mode=="y"):
        end=str(inp)[2]+str(inp)[3]
    if(mode=="m"):
        if(mo.index((inp.title()))+1<10):
            end=("0"+str(mo.index(inp.title())+1))
        else:
            end=str(mo.index(inp.title())+1)
    if(mode=="d"):
        end=str(inp)
    return end
```
These two converts the `dd/mm/yy` format to written date and vice versa. The mode consists of `(f)ull`, `(y)ear`, `(m)onth`, `(d)ay`; outputting respective formats.

## Date, month, year, and total-date validator (`dv(d,m,y)`, `mv(m)`, `yv(year)`, and `tv(date)`)
```py
# Date validator
def dv(d,m,y): 
    stat="INVALID"
    d=int(d)
    y=int(y)
    if(d>0):
        if(m=="February"): # Leap year
            if(y%4==0 and d<=29):
                stat="VALID"
            elif(y%4!=0 and d<=28):
                stat="VALID"
        elif(((mo.index(m)+1)%2)==0 and d<=31):
            stat="VALID"
        elif(((mo.index(m)+1)%2)!=0 and d<=30):
            stat="VALID"
    if(stat=="VALID"):
        if(int(ntd("d", td))>d):
            stat="HIGHER"
        elif(int(ntd("d", td))<=d):
            stat="VALID"
    return stat

# Month validator
def mv(m):
    stat="INVALID"
    if((str(m).title()) in mo):
        if(mo.index(ntd("m", td))>mo.index(m)):
            stat="HIGHER"
        elif(mo.index(ntd("m", td))<=mo.index(m)):
            stat="VALID"
    return stat

# Year validator
def yv(year):
    stat="INVALID"
    year=int(year)
    if(year<3000 and year>=2000):
        if(year>int(ntd("y", td))):
            stat="VALID"
        elif(year==int(ntd("y",td))):
            stat="EQUAL"
    return stat

# Total validator
def tv(date):
    invalid="NONE"
    cy=ntd("y", date)
    cm=ntd("m", date)
    cd=ntd("d", date)
    vy=yv(cy)
    vm=mv(cm)
    vd=dv(cd, cm, cy)
    if(vy=="INVALID" or vm=="INVALID" or vd=="INVALID"):
        invalid="FULL"
    elif(vy=="EQUAL"):
        if(vm=="HIGHER"):
            invalid="OVER"
        elif(vm=="VALID"):
            if(vd=="HIGHER"):
                invalid="OVER"
    return invalid
```
Self-explanatory. This verifies the validity entirely, not just the number format.

## Date error catcher (`dec(date)`)
```py
# Date error catcher
def dec(date):
    try:
        int(date[0]+date[1])
        int(date[3]+date[4])
        int(date[6]+date[7])
    except ValueError:
        return "FAKEDATE"
    else:
        try:
            ntd("m", date)
        except IndexError:
            return "FAKEDATE"
        else:
            if(len(date)!=8):
                return "FAKEDATE"
            else:
                return "VALID"
```
This function is used on the main function to make sure minor errors (out of array index and invalid type) are catched before going to the total date verifier.

## Free building and free building final function
```py
def fb(arr, num, date, hour): 
    global mro
    vi = False
    while(vi==False): # Input loop
        cc()
        print(f"Building {num} is fully free")
        hc = input(f"Please type the starting hour you want to book ({sh}-{ch-hour}) [c to cancel | n to pick other building]: ")
        # Starting hours input section
        # ----------------------------
        if(icc(hc)=="INT" and (int(hc)>=sh) and (int(hc)<=(ch-hour))): # Starting hours correct input
            while(vi==False):
                room=input(f"Please type the room number desired (1-{Rn}) [c to cancel]: ")
                # Room input section
                # ------------------
                if(icc(room)=="INT" and (int(room)>0) and (int(room)<=Rn)): # Room correct input
                    name=str(input("Please type the booker's name: "))
                    print(f"Okay Mr./Mrs./Ms. {name}, your booking has been made between {hc}.00-{int(hc)+hour}.00")
                    # Input everything to building array
                    arr[2][num-1][int(room)-1].append(hc)
                    arr[3][num-1][int(room)-1].append(str(hour))
                    arr[4][num-1][int(room)-1].append(name)
                    arr[5][num-1][int(room)-1].append(date)
                    if(date==td):
                        arr[6][num-1]=int(arr[6][num-1])-hour
                    if(date not in arr[7]):
                        od(date, arr)
                    if(date!=td):
                        arr[8][arr[7].index(date)][int(num)-1]="OCCUPIED"
                    vi=True
                    mro=False
                    time.sleep(5)
                elif(icc(room)=="FAIL"): # Room invalid input
                    print("Input must be a whole number!")
                    time.sleep(2)
                elif(icc(room)=="SIGINT"): # Room break
                    vi=True
                    print("Booking cancelled.")
                    time.sleep(3)
                    mro=False
                else: # Room out of range
                    print("Input must be in the range given!")
                    time.sleep(2)
                # --------------------
        elif(icc(hc)=="FAIL"): # Starting hours invalid input
            print("Input must be a whole number!")
            time.sleep(2)
        elif(icc(hc)=="SIGINT"): # Starting hours break
            print("Booking cancelled.")
            time.sleep(2)
            mro=False
            vi=True
        elif(icc(hc)=="SKIP"): # Skip to the next building
            print("Picking other building...")
            opt[0].append(f"{num}")
            opt[1].append(f"FBN")
            opt[2].append(f"{sh}")
            time.sleep(2)
            return "PICK"
        else: # Hours out of range
            print("Input must be in the range given!")
            time.sleep(2)
        # ------------------------------

# Fully free building (After choice choosing version)
def fbf(arr, num, date, hour): 
    vi = False
    num=int(num)
    hour=int(hour)
    while(vi==False): # Input loop
        print(f"Building {num} booking")
        hc = input(f"Please type the starting hour you want to book ({sh}-{ch-hour}): ")
        # Starting hours input section
        # ----------------------------
        if(icc(hc)=="INT" and (int(hc)>=sh) and (int(hc)<=(ch-hour))): # Starting hours correct input
            while(vi==False):
                room=input(f"Please type the room number desired (1-{Rn}): ")
                # Room input section
                # ------------------
                if(icc(room)=="INT" and (int(room)>0) and (int(room)<=Rn)): # Room correct input
                    name=str(input("Please type the booker's name: "))
                    print(f"Okay Mr./Mrs./Ms. {name}, your booking has been made between {hc}.00-{int(hc)+hour}.00")
                    # Input everything to building array
                    arr[2][num-1][int(room)-1].append(hc)
                    arr[3][num-1][int(room)-1].append(str(hour))
                    arr[4][num-1][int(room)-1].append(name)
                    arr[5][num-1][int(room)-1].append(date)
                    if(date==td):
                        arr[6][num-1]=int(arr[6][num-1])-hour
                    if(date not in arr[7]):
                        od(date, arr)
                    if(date!=td):
                        arr[8][arr[7].index(date)][int(num)-1]="OCCUPIED"
                    vi=True
                    mro=False
                    time.sleep(5)
                elif(icc/(room)=="FAIL"): # Room invalid input
                    print("Input must be a whole number!")
                    time.sleep(2)
                else: # Room out of range
                    print("Input must be in the range given!")
                    time.sleep(2)
                # --------------------
        elif(icc(hc)=="FAIL"): # Starting hours invalid input
            print("Input must be a whole number!")
            time.sleep(2)
        elif(icc(hc)=="SKIP"): # Skip to the next building
            print("Picking other building...")
            opt[0].append(f"{num}")
            opt[1].append(f"FBN")
            opt[2].append(f"{sh}")
            time.sleep(2)
            return "PICK"
        else: # Hours out of range
            print("Input must be in the range given!")
            time.sleep(2)
        # ------------------------------
```
These 2 functions basically gives a different landing for booking finalization. Rather than waiting at the `choice()` function, users can finalize their booking here.

## Non-free building function
```py
# Occupied building
def nfb(arr, num, date, hour):
    shp=int(sh)
    hour=int(hour)
    for i in range(Rn):
        if not arr[2][num-1][i]: # Empty Schedule Room
            reps=((oh//hour))
            for k in range(reps):
                opt[0].append(f"{num}")
                opt[1].append(f"{i+1}")
                opt[2].append(f"{shp}")
                shp+=hour
            shp=int(sh)
        else: # Non empty schedule room
            move=False
            for j in range(len(arr[5][num-1][i])):
                if(arr[5][num-1][i][j]==date):
                    while(shp<oh and shp<int(arr[2][num-1][i][j])):
                        time.sleep(3)
                        if(shp!=int(arr[2][num-1][i][j])):
                            time.sleep(2)
                            if((shp+hour)<=int(arr[2][num-1][i][j])):
                                time.sleep(3)
                                opt[0].append(f"{num}")
                                opt[1].append(f"{i+1}")
                                opt[2].append(f"{shp}")
                                shp+=hour
                            else:
                                move=True
                        else:
                            move=True
                        if(move==True):
                            shp=int(arr[2][num-1][i][j])+int(arr[3][num-1][i][j])
                            time.sleep(3)
                            move=False
                    csg=((sh+oh)-shp)//hour
                    for k in range(csg):
                        opt[0].append(f"{num}")
                        opt[1].append(f"{i+1}")
                        opt[2].append(f"{shp}")
                        shp+=hour
            shp=int(sh)
```
This function is the automatic process of retrieving the list of hours that users can rent on a non-free building. This function produces no visible output whatsoever.

## Choice function
```py
# Choosing an option (non free and trigger to fbf())
def choice(arr, date, hour,chopt):
    if not chopt[0]: # All buildings are full
        cc()
        print(f"Sorry, all buildings are full at the date you chose ({ntd("f", date)})")
        time.sleep(1)
        print("Please try on another date.")
        time.sleep(3)
    else:
        vav=False
        while(vav==False):
            cc()
            time.sleep(5)
            optn=0
            for q in range(len(chopt[0])): # Printing options
                optn=q
                if(chopt[1][q]=="FBN"): # Free building
                    print(f"[{q+1}] Building {chopt[0][q]} (Full day)")
                else: # Specific hour ranges.
                    print(f"[{q+1}] Building {chopt[0][q]} | Room {chopt[1][q]} -> {chopt[2][q]}.00 - {int(chopt[2][q])+int(hour)}.00")
            cho=int(input(f"Please pick an option using the option's number. 1-{optn+1}: "))
            # Input verifier
            if(icm(cho)=="INT" and (cho>0) and (cho<=optn)): 
                if(chopt[1][cho-1]=="FBN"):
                    fbf(arr, chopt[0][cho-1], date, hour)
                    vav=True
                else:
                    name=str(input("Please enter the booker's name: "))
                    print(f"Okay Mr./Mrs./Ms. {name}, your booking has been made between {chopt[2][cho-1]}.00-{int(chopt[2][cho-1])+int(hour)}.00")
                    # Input everything to building array
                    arr[2][int(chopt[0][cho-1])][int(chopt[1][cho-1])].append(chopt[2][cho-1])
                    arr[3][int(chopt[0][cho-1])][int(chopt[1][cho-1])].append(str(hour))
                    arr[4][int(chopt[0][cho-1])][int(chopt[1][cho-1])].append(name)
                    arr[5][int(chopt[0][cho-1])][int(chopt[1][cho-1])].append(date)
                    if(date==td):
                        arr[6][int(chopt[0][cho-1])]=int(arr[6][chopt[0][cho-1]])-hour
                    if(date not in arr[7]):
                        od(date, arr)
                    if(date!=td):
                        arr[8][arr[7].index(date)][int(chopt[0][cho-1])]="OCCUPIED"
                    vav=True
                    time.sleep(5)
            elif(icm(cho)=="FAIL"): 
                print("Input must be a whole number!")
                time.sleep(2)
            elif(icm(cho)=="SIGINT"):
                vav=True
                global mro
                mro=False
                print("Booking cancelled.")
                time.sleep(2)
            else: 
                print("Input must be in the range given!")
                time.sleep(2)
```
This is the finalization if the free building options arent utilized. User can either make a choice here or in the `fbf()` if the choice picked is a free building.

### The main function is everything under the `while(main==True):` line

# Building Array Functionality Explanation
## The `BA` Array
```yaml
[["1",                                      "2",                                      "3"], --> Building Number
[["1","2","3","4","5"],                     ["1","2","3","4","5"],                    ["1","2","3","4","5"]], --> Room number
[[["2", "15"],[],[],[],[]],                 [[],[],["7"],[],["12"]],                  [[],[],[],[],[]]], --> Starting hours
[[["3", "1"],[],[],[],[]],                  [[],[],["5"],[],["2"]],                   [[],[],[],[],[]]], --> Hours of booking
[[["Wang", "John"],[],[],[],[]],            [[],[],["Schon"],[],["Rivet"]],           [[],[],[],[],[]]], --> Booker names
[[["12/10/26", "06/05/26"],[],[],[],[]],    [[],[],["13/01/27"],[],["18/03/26"]],     [[],[],[],[],[]]], --> Booking dates
[17,                                        18,                                       18], --> Hours left for today in respective buildings
-------------------------------------------------------------------------------------------------------------------------------------------
["12/10/26",                    "13/01/27",                    "18/03/26"], --> Dates reserved in the future
[["OCCUPIED","FREE","FREE"],    ["FREE","OCCUPIED","FREE"],    ["FREE","OCCUPIED","OCCUPIED"]]] --> Status of each building in the reserved dates
```
The BA array is the master buildings array. It is layered on the information above. Notice a barrier sitting between the 7 and 8th array. The top array works together, they track the daily changes while the bottom keeps the extra informations about the future dates.

### Let's try to read the information inferred from the array layering above
- Mr. **Wang** booked an appointment at **2 AM** for **3 hours** on **12th October 2026**, choosing **Building 1**, **room 2** as their booking. _As result, **17 hours** is left to be booked by other people in that building for today_
- Mr **Rivet** booked an appointment at **12 PM** for **2 hours** on **18 March 2026**, choosing **Building 2**, **room 5** as their booking. _The hours left on that building remains unchanged because Mr. Rivet's booking is not for today._ Instead, the **Building 2** for the date **18 Match 2026** status is **Occupied**.
### `What is the purpose of the 8th and 9th row? Doesn't the booking dates already verify when the booking starts?`
It's to simplify the program on determining whether or not a building in a date picked by a new booker is free or not, since free building procedure is differentiated than non-free building.

# Working flow
## Building owner configuration
Building owner configures the building number (`Bn`), room number (`Rn`), and today's date (`td`) by themselves in the `main.py` file directly
## Booking flowchart
_This flowchart is grossly underexplained. Please refer to code comments for more detailed explanations._
```
Booking ----> input booking date -----> input how many hours of booking -----------------------------------------> Is the building fully free? -------  
                                                                        ^    (Building n full?)   |    NO                                             |
                                                                        |                         |                                                   |
                                                                        |[loop for number of Bn]  | YES                                               |
                                                                        |                         |                                                   |
                                                                        |                         V                                                   |
                                                                        ------------------ Next building                                              |
                                                                        ^                                                                             |
                                                                        |                                     NO                                      |
                                                                        |  nbf() (store in options array) <-------------------------------------------|
                                                                        |      |                                                                      |
                            [Finish] <--------- choice() <----          |      |                                      PICK                         YES|
                                                               \        |      |          [Finish] <----- fb()<---------------------------------------|
                                                                \       |      |                                        (Pick this building?)         |
                                                                  \     |      /                                                                      |
                                                                   \ _ _| _ _ /                                                                     NO|
                                                                        |                                                                             |
                                                                        |---------------------- Store in options (opt) as full building --------------|
```
