From the HTML source of https://flow.polar.com/settings/profile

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
38|Road biking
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
82|Multisport
83|Other indoor
103|Pool swimming

Theses appear to correlate with the sport types used in the v2 training-session-create requests.

Hint:
```sh
sed -nre \
  's|^<option value=([0-9]+)>([^<]+)</option>$|        map.insert(\1, TCX_); // \2|p' profile.html | \
  sort -k 1.20n -u
```