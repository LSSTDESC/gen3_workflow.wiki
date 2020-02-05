## 2020-02-05  Small dataset for initial development work

As a starter dataset for doing the initial development, I decided to find 5 full visits in each band that covered our standard tract, 3828.  The script I wrote gets the tract center from the DC2 `skyMap.pickle` file and finds all visits in the first year whose pointing is within 1.5 degrees of the tract center and prints out the first five of those visits for each band:
```
[cori11] python find_gen3_dev_visits.py 
u 2337
u 180000
u 180001
u 218326
u 235058

g 159471
g 183772
g 183818
g 254358
g 254379

r 193189
r 193233
r 193849
r 193888
r 202590

i 192355
i 211099
i 211141
i 211490
i 211545

z 7998
z 8029
z 13331
z 32681
z 209018

y 5884
y 12466
y 12483
y 37657
y 189318

[cori11]
```
Plotting the CCDs for all 30 of these visits on the DC2 region and overlaying tract 3828, we have
![](https://github.com/LSSTDESC/gen3_workflow/blob/issue%231_dev_dataset/data/gen3_dev_dataset.png)

Here's [the PR with the code](https://github.com/LSSTDESC/gen3_workflow/pull/2) used here.