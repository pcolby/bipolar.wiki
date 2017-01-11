From the HTML source of https://flow.polar.com/settings/sports

Value|Sport
-----|-----
1|Running
2|Cycling
3|Walking
4|Jogging
5|Mountain biking
6|Skiing
7|Downhill skiing
8|Rowing
9|Nordic walking
10|Skating
11|Hiking
12|Tennis
13|Squash
14|Badminton
15|Strength training
16|Other outdoor
17|Treadmill running
18|Indoor cycling
19|Road running
20|Circuit training
22|Snowboarding
23|Swimming
24|Freestyle XC skiing
25|Classic XC skiing
27|Trail running
28|Ice skating
29|Inline skating
30|Roller skating
32|Group exercise
33|Yoga
34|Crossfit
35|Golf
36|Track&amp;field running
38|Road cycling
39|Soccer
40|Cricket
41|Basketball
42|Baseball
43|Rugby
44|Field hockey
45|Volleyball
46|Ice hockey
47|Football
48|Handball
49|Beach volley
50|Futsal
51|Floorball
52|Dancing
53|Trotting
54|Riding
55|Cross-trainer
56|Fitness martial arts
57|Functional training
58|Bootcamp
59|Freestyle roller skiing
60|Classic roller skiing
61|Aerobics
62|Aqua fitness
63|Step workout
64|Body&amp;Mind
65|Pilates
66|Stretching
67|Fitness dancing
68|Triathlon
69|Duathlon
70|Off-road triathlon
71|Off-road duathlon
83|Other indoor
84|Orienteering
85|Ski orienteering
86|Mountain bike orienteering
87|Biathlon
88|Sailing
89|Wheelchair racing
90|Disc golf
91|Table tennis
92|Ultra running
94|Climbing (indoor)
95|Kayaking
96|Canoeing
100|Kitesurfing
101|Windsurfing
102|Surfing
103|Pool swimming
104|Finnish baseball
105|Open water swimming
107|Wakeboarding
108|Water skiing
109|Boxing
110|Kickboxing
111|Mobility (dynamic)
112|Telemark skiing
113|Backcountry skiing
114|Gymnastics
115|Judo
116|Snowshoe trekking
117|Indoor rowing
118|Spinning
119|Street
120|Latin
121|Show
122|Ballet
123|Jazz
124|Modern
125|Ballroom
126|Core
127|Mobility (static)
128|LES MILLS BODYPUMP
129|LES MILLS BODYATTACK
130|LES MILLS BODYCOMBAT
131|LES MILLS GRIT Cardio
132|LES MILLS GRIT Strength
133|LES MILLS GRIT Plyo
134|LES MILLS SH&#x27;BAM
135|LES MILLS RPM
136|LES MILLS BODYJAM
137|LES MILLS BODYSTEP
138|LES MILLS SPRINT
139|LES MILLS BODYVIVE
140|LES MILLS BODYBALANCE
141|LES MILLS THE TRIP
142|LES MILLS CXWORX

Theses appear to correlate with the sport types used in the v2 training-session-create requests.

Hint:
```sh
sed -nre 's/\s*sports\[([0-9]+)\].*name:\s+"([^"]+)".*/\1|\2/p' Sport\ profiles\ -\ Polar\ Flow.html | sort -n
```